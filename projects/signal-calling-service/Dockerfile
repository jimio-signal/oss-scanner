# Signal-Calling-Service (https://github.com/signalapp/Signal-Calling-Service), the server side of Signal's group
# calls: the backend SFU that forwards media between call participants, and the frontend that manages calls.
#
# Built the way CI builds it: the whole workspace, its test binaries, and the fuzz targets in backend/fuzz (a separate
# workspace, built with --cfg fuzzing on stable as CI's fuzz clippy step does). CI's "Storage tests" are not prepared:
# they need a DynamoDB service, which the scan cannot run. The toolchain follows rust-toolchain. The base is Debian 13
# (trixie), which the backend and frontend Dockerfiles build production on, and protoc comes from its
# protobuf-compiler, as there.
FROM debian:trixie
ENV DEBIAN_FRONTEND=noninteractive \
    LANG=C.UTF-8 \
    LC_ALL=C.UTF-8
RUN apt-get update && apt-get install -y --no-install-recommends \
      ca-certificates curl git build-essential cmake pkg-config python3 protobuf-compiler \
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

# Scanner contract: the scanner builds this Dockerfile with the Signal-Calling-Service checkout as the build context,
# and the checkout must live inside the image, at /src.
COPY . /src
WORKDIR /src

# Installs the toolchain that rust-toolchain names (a stable release) and the current stable, which CI uses for the
# fuzz targets, then fetches every crate both workspaces need, libsignal's git dependencies included. backend/fuzz has
# no Cargo.lock, so its dependencies resolve to the versions current at build time.
RUN rustup toolchain install "$(cat rust-toolchain)" --profile minimal \
    && rustup toolchain install stable --profile minimal \
    && cargo fetch --locked \
    && cd backend/fuzz && cargo +stable fetch

# Build the workspace and every test binary, as CI's Build and Quick tests steps do, plus the dynamic_config tests
# (`cargo test -p calling_common dynamic_config --features=dynamic_config`), so the tests run offline during the scan.
RUN cargo build --locked \
    && cargo test --locked --no-run \
    && cargo test --locked -p calling_common --features=dynamic_config --no-run

# The fuzz targets (ice, rtp, rtcp, transportcc, googcc, dependency_descriptor), built as CI checks them.
RUN cd backend/fuzz && RUSTFLAGS="--cfg fuzzing" cargo +stable build

# The scan has no network. Make every later cargo command offline, so that a forgotten --offline cannot stall on the
# registry.
ENV CARGO_NET_OFFLINE=true
