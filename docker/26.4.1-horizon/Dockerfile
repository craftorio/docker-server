# Horizon: Minecraft 26.4.1 rewritten in Rust (no Java, no ultra-core agent). Build context: ./docker, with the
# sources of craftorio/horizon at the commit in HORIZON_COMMIT checked out into 26.4.1-horizon/horizon-src
# (the workflow and build.sh do it). Based on packaging/server/Dockerfile of that repository. The commit's
# research-lock.json must pin Minecraft 26.4.1: horizon-server looks for the prepared files of its own version.
#
# The image holds none of Minecraft's files: mount the prepared resources (horizon/resources of the client
# bundle) read-only on /opt/horizon/.local/horizon-client/26.4.1. The server folder is the /opt/craftorio volume;
# the first start writes server.toml there from HORIZON_* (WORLD, SEED, PORT, WHITELIST, PLAYERS, OP), later
# starts use the file. Players log in through Craftorio's accounts: HORIZON_API_DISCOVERY. Mods: <id>.hmod in
# horizon-mods/ of the server folder, turned on by `mod.<id>:true` lines in horizon-mods.txt there; clients must
# have exactly the same mods (craftorio-launcher ships them, apps/horizon-mods).
FROM rust:1-slim-bookworm AS build
WORKDIR /src
COPY 26.4.1-horizon/horizon-src/ .
ARG HORIZON_GAME_BUILD_ID
# Linux ARM64: the game's code is past the 128 MB reach of a direct call, and GNU ld (bookworm) stops with
# "relocation truncated to fit: R_AARCH64_CALL26". lld places the thunks. The flags take the place of the
# checkout's build.rustflags, so -Zthreads=8 is said again. The variable is read only for an ARM64 target.
RUN apt-get update && apt-get install -y --no-install-recommends lld && rm -rf /var/lib/apt/lists/*
ENV CARGO_TARGET_AARCH64_UNKNOWN_LINUX_GNU_RUSTFLAGS="-Zthreads=8 -C link-arg=-fuse-ld=lld"
# The server build of the game (no sound, no controllers: neither ALSA nor udev, and no SDL3, so no cmake) as
# horizon-engine, and beside it the Rust standard library WebAssembly mods link against: without it the game refuses
# every wasm mod (the mod tool builds it with the toolchain it pins, through rustup).
RUN cargo build --release --locked -p horizon-game --no-default-features --bin horizon-client \
    && cargo build --release --locked -p horizon-server --bin horizon-server \
    && cargo build --release --locked -p cargo-horizon-mod \
    && mkdir /out && cp target/release/horizon-client /out/horizon-engine && cp target/release/horizon-server /out/ \
    && target/release/cargo-horizon-mod horizon-mod wasm-std /out/horizon-wasm-std.wasm

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates \
    && rm -rf /var/lib/apt/lists/* \
    && groupadd -g 1000 craftorio \
    && useradd -u 1000 -d /opt/craftorio -g craftorio -s /usr/sbin/nologin -m craftorio \
    && mkdir -p /opt/horizon/.local/horizon-client \
    && chown craftorio:craftorio /opt/craftorio
COPY --from=build /out/ /opt/horizon/

ENV PATH=/opt/horizon:$PATH \
    HORIZON_NO_AUDIO=1 \
    HORIZON_NO_UPDATE_CHECK=1 \
    HORIZON_EULA=true \
    HORIZON_WHITELIST=false \
    HORIZON_API_DISCOVERY=https://mc.craftorio.com/discovery/minecraft/client

USER craftorio
WORKDIR /opt/craftorio
VOLUME ["/opt/craftorio"]
EXPOSE 25565
# SIGTERM makes horizon-server save and stop the game cleanly: run with --stop-timeout 180.
CMD ["sh", "-c", "test -f server.toml || horizon-server init --yes || exit 1; exec horizon-server run"]
