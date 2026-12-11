FROM debian:trixie-slim@sha256:b6e2a152f22a40ff69d92cb397223c906017e1391a73c952b588e51af8883bf8

ARG NANOSP_SDK_VERSION=v27.5.1
ARG NANOX_SDK_VERSION=v27.5.1
ARG STAX_SDK_VERSION=v27.5.1
ARG FLEX_SDK_VERSION=v27.5.1
ARG APEX_P_SDK_VERSION=v27.5.1
ARG APOLLO_SDK_VERSION=v27.5.1

ARG DOXYGEN_VERSION=1.9.8
ARG DOXYGEN_SHA256=05e3d228e8384b5f3af9c8fd6246d22804acb731a3a24ce285c8986ed7e14f62

ARG CLANG_MAJOR=21
ARG CLANG_NIGHTLY=1:21.1.8~++20251221033036+2078da43e25a-1~exp1~20251221153213.50

RUN DEBIAN_FRONTEND=noninteractive apt-get update && apt-get upgrade -y && apt-get install -y --no-install-recommends \
        autoconf \
        automake \
        bison \
        build-essential \
        cmake \
        curl \
        flex \
        gcc-arm-none-eabi \
        git \
        gpg \
        jq \
        lcov \
        libbsd-dev \
        libcmocka-dev \
        libjson-xs-perl \
        libnewlib-arm-none-eabi \
        libtool \
        make \
        ninja-build \
        pkg-config \
        protobuf-compiler \
        python-is-python3 \
        python3 \
        python3-pip \
        ruby && \
    # Keep only the Nano S multilib
    for d in /usr/lib/arm-none-eabi/lib /usr/lib/gcc/arm-none-eabi/*; do \
        rm -rf "$d/arm" && \
        find "$d/thumb" -mindepth 1 -maxdepth 1 ! -name v6-m -exec rm -rf {} + && \
        find "$d/thumb/v6-m" -mindepth 1 -maxdepth 1 ! -name nofp -exec rm -rf {} + ; \
    done && \
    # Build doxygen without libclang (Debian's one pulls LLVM 19)
    curl -sSfL -o /tmp/doxygen.tar.gz \
        "https://github.com/doxygen/doxygen/releases/download/Release_$(echo "$DOXYGEN_VERSION" | tr . _)/doxygen-${DOXYGEN_VERSION}.src.tar.gz" && \
    echo "${DOXYGEN_SHA256}  /tmp/doxygen.tar.gz" | sha256sum -c - && \
    tar -xzf /tmp/doxygen.tar.gz -C /tmp && \
    cmake -S /tmp/doxygen-${DOXYGEN_VERSION} -B /tmp/doxygen-build -G Ninja -DCMAKE_BUILD_TYPE=Release -Duse_libclang=OFF && \
    cmake --build /tmp/doxygen-build && \
    install -s /tmp/doxygen-build/bin/doxygen /usr/local/bin/doxygen && \
    rm -rf /tmp/doxygen.tar.gz /tmp/doxygen-${DOXYGEN_VERSION} /tmp/doxygen-build && \
    apt-get purge -y --auto-remove bison flex

# Install clang 21 toolchain
RUN curl https://apt.llvm.org/llvm-snapshot.gpg.key | gpg --dearmor -o /usr/share/keyrings/llvm-archive-keyring.gpg && \
    echo "deb [signed-by=/usr/share/keyrings/llvm-archive-keyring.gpg] https://apt.llvm.org/trixie/ llvm-toolchain-trixie-$CLANG_MAJOR main" > /etc/apt/sources.list.d/llvm.list && \
    echo "deb-src [signed-by=/usr/share/keyrings/llvm-archive-keyring.gpg] https://apt.llvm.org/trixie/ llvm-toolchain-trixie-$CLANG_MAJOR main" >> /etc/apt/sources.list.d/llvm.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends clang-$CLANG_MAJOR=${CLANG_NIGHTLY} clang-format-$CLANG_MAJOR=${CLANG_NIGHTLY} clang-tools-$CLANG_MAJOR=${CLANG_NIGHTLY} \
                                           lld-$CLANG_MAJOR=${CLANG_NIGHTLY} llvm-$CLANG_MAJOR=${CLANG_NIGHTLY} && \
    update-alternatives --install /usr/bin/clang clang /usr/bin/clang-$CLANG_MAJOR 100 && \
    update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-$CLANG_MAJOR 100 && \
    update-alternatives --install /usr/bin/clang-format clang-format /usr/bin/clang-format-$CLANG_MAJOR 100 && \
    update-alternatives --install /usr/bin/lld lld /usr/bin/lld-$CLANG_MAJOR 100 && \
    update-alternatives --install /usr/bin/llvm-ar llvm-ar /usr/bin/llvm-ar-$CLANG_MAJOR 100 && \
    update-alternatives --install /usr/bin/llvm-ranlib llvm-ranlib /usr/bin/llvm-ranlib-$CLANG_MAJOR 100 && \
    update-alternatives --install /usr/bin/llvm-objcopy llvm-objcopy /usr/bin/llvm-objcopy-$CLANG_MAJOR 100 && \
    update-alternatives --install /usr/bin/llvm-objdump llvm-objdump /usr/bin/llvm-objdump-$CLANG_MAJOR 100 && \
    update-alternatives --install /usr/bin/llvm-nm llvm-nm /usr/bin/llvm-nm-$CLANG_MAJOR 100 && \
    update-alternatives --install /usr/bin/scan-build scan-build /usr/bin/scan-build-$CLANG_MAJOR 100 && \
    update-alternatives --install /usr/bin/scan-view scan-view /usr/bin/scan-view-$CLANG_MAJOR 100 && \
    rm -rf /var/lib/apt/lists/*

# XXX dirty fix related to B2CA-2754
# TO BE REMOVED when the issue is fixed in the bip32 and coincurve package.
COPY ./lite/pip-constraints.txt /opt/pip-constraints.txt
ENV PIP_CONSTRAINT=/opt/pip-constraints.txt

# Python package to load app onto device
RUN pip3 install --break-system-packages --no-cache-dir "ledgerblue==0.1.58" tomli-w ledgered semver lcov_cobertura

# Unified SDK
ARG LEDGER_SECURE_SDK=/opt/ledger-secure-sdk
ARG LEDGER_SECURE_SDK_REPO=https://github.com/LedgerHQ/ledger-secure-sdk.git

# Optional token to clone
RUN --mount=type=secret,id=github_token \
    if [ -s /run/secrets/github_token ]; then \
        set -- -c "http.extraHeader=Authorization: Basic $(printf 'x-access-token:%s' "$(cat /run/secrets/github_token)" | base64 -w0)"; \
    fi && \
    git "$@" clone "$LEDGER_SECURE_SDK_REPO" "$LEDGER_SECURE_SDK"

# Latest Nano S SDK (OS nanos_2.1.0 => based on API_LEVEL LNS)
ENV NANOS_SDK=/opt/nanos-secure-sdk

ENV NANOX_SDK=/opt/nanox-secure-sdk
ENV NANOSP_SDK=/opt/nanosplus-secure-sdk
ENV STAX_SDK=/opt/stax-secure-sdk
ENV FLEX_SDK=/opt/flex-secure-sdk
ENV APEX_P_SDK=/opt/apex-secure-sdk
ENV APOLLO_SDK=/opt/apollo-secure-sdk

# Default SDK
ENV BOLOS_SDK=$NANOSP_SDK

RUN git -C "$LEDGER_SECURE_SDK" worktree add -d "$NANOS_SDK" lns-2.1.0-v24.0 && \
    git -C "$LEDGER_SECURE_SDK" worktree add -d "$NANOX_SDK"  $NANOX_SDK_VERSION && \
    git -C "$LEDGER_SECURE_SDK" worktree add -d "$NANOSP_SDK" $NANOSP_SDK_VERSION && \
    git -C "$LEDGER_SECURE_SDK" worktree add -d "$STAX_SDK"   $STAX_SDK_VERSION && \
    git -C "$LEDGER_SECURE_SDK" worktree add -d "$FLEX_SDK"   $FLEX_SDK_VERSION && \
    git -C "$LEDGER_SECURE_SDK" worktree add -d "$APEX_P_SDK" $APEX_P_SDK_VERSION && \
    git -C "$LEDGER_SECURE_SDK" worktree add -d "$APOLLO_SDK" $APOLLO_SDK_VERSION && \
    echo nanos  > $NANOS_SDK/.target && \
    echo nanox  > $NANOX_SDK/.target && \
    echo nanos2 > $NANOSP_SDK/.target && \
    echo stax   > $STAX_SDK/.target && \
    echo flex   > $FLEX_SDK/.target && \
    echo apex_p > $APEX_P_SDK/.target && \
    echo apollo > $APOLLO_SDK/.target

WORKDIR /app

# Work around the git security to be able to get informations from repositories
# even if the container is not run with root UID/GID
RUN git config --system --add safe.directory "*"
