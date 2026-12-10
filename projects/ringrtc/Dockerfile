# RingRTC (https://github.com/signalapp/ringrtc), Signal's calling library: call signaling, group calls and the Rust
# side of its WebRTC integration, used by Signal's Android, iOS and Desktop apps.
#
# Built the way CI's Tests job builds it: the ringrtc and mrp crates with the `sim` feature, which replaces WebRTC with
# a simulation. Signal's WebRTC fork (webrtc-sys) is not built: it is far too large for the build's time limit, and
# the `native` and `electron` features that need it download a prebuilt binary. The toolchain follows rust-toolchain,
# and protoc follows CI's install-protoc action.
FROM ubuntu:26.04
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8
# libpulse-dev is in CI's Tests job (cubeb, for the native audio device, needs it).
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git unzip build-essential pkg-config python3 libpulse-dev \
    && rm -rf /var/lib/apt/lists/*

ARG RUSTUP_VERSION=1.29.2
ARG RUSTUP_HASH=5be191e8c70a5007074254cb74d78dbfdd25cd5a61c27de7b8e5410122ec24f4
ENV RUSTUP_HOME=/opt/rustup \
    CARGO_HOME=/opt/cargo \
    PATH="/opt/cargo/bin:${PATH}"
RUN curl --proto '=https' --tlsv1.2 -fsSL -o /tmp/rustup-init \
      "https://static.rust-lang.org/rustup/archive/${RUSTUP_VERSION}/x86_64-unknown-linux-gnu/rustup-init" \
    && echo "$RUSTUP_HASH  /tmp/rustup-init" | sha256sum -c - \
    && chmod +x /tmp/rustup-init \
    && /tmp/rustup-init -y --profile minimal --default-toolchain none --no-modify-path \
    && rm /tmp/rustup-init

# The sha256 is the digest GitHub publishes for this release asset.
ARG PROTOC_VERSION=35.1
ARG PROTOC_HASH=6930ebf62bd4ea607b98fff052596c6ee564b9835b4ce172c75a3f53ae9d91b7
RUN curl --proto '=https' --tlsv1.2 -fsSL -o /tmp/protoc.zip \
      "https://github.com/protocolbuffers/protobuf/releases/download/v${PROTOC_VERSION}/protoc-${PROTOC_VERSION}-linux-x86_64.zip" \
    && echo "$PROTOC_HASH  /tmp/protoc.zip" | sha256sum -c - \
    && unzip -q -o /tmp/protoc.zip -d /usr/local bin/protoc 'include/*' \
    && rm /tmp/protoc.zip

# Scanner contract: the scanner builds this Dockerfile with the ringrtc checkout as the build context, and the checkout
# must live inside the image, at /src.
COPY . /src
WORKDIR /src

# Installs the toolchain that rust-toolchain names, then fetches every crate in Cargo.lock, git dependencies (libsignal's
# zkgroup) included.
RUN rustup toolchain install "$(cat rust-toolchain)" --profile minimal \
    && cargo fetch --locked

# Build the crates and test binaries that CI's src/rust/scripts/run-tests runs, so the tests run offline during the
# scan: cd src/rust && ./scripts/run-tests
RUN cargo build --locked -p mrp -p ringrtc --features sim \
    && cargo test --locked -p mrp -p ringrtc --features sim --no-run

# The scan has no network. Make every later cargo command offline, so that a forgotten --offline cannot stall on the
# registry.
ENV CARGO_NET_OFFLINE=true
