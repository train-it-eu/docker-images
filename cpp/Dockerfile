# The MIT License (MIT)
# Copyright (c) 2025 Mateusz Pusz

# C++ development Docker image

# Get the image base
FROM trainiteu/ubuntu

# Tool versions
ARG GCC_VERSION=16
ARG CLANG_VERSION=23
# clangd's own release, the newest of the CLANG_VERSION major (see the clangd step below)
ARG CLANGD_VERSION=23.1.0
ARG CMAKE_VERSION=4.4.4

# The compiler versions, for the images built on this one
ENV GCC_VERSION=${GCC_VERSION}
ENV CLANG_VERSION=${CLANG_VERSION}

ENV CONAN_HOME=${HOME}/.conan2
ENV PIPX_HOME=${HOME}/.pipx
ENV PIPX_BIN_DIR=${HOME}/.local/bin
ENV PATH="${PIPX_BIN_DIR}:${PATH}"

# Create pipx directories and set permissions
RUN mkdir -p ${PIPX_HOME} ${PIPX_BIN_DIR} ${CONAN_HOME}

# Install needed packages
RUN sudo install-packages \
    # C++ compiler (latest version)
    g++-${GCC_VERSION} \
    # Fast build system
    ninja-build \
    # Debugging tools
    gdb \
    # Static analysis
    cppcheck \
    # Memory debugging and profiling
    valgrind \
    # Python package installers
    python3-pip \
    python-is-python3 \
    # Modern Python tool installer (isolated environments)
    pipx

# The newest released Clang comes from apt.llvm.org, added by hand rather than with its llvm.sh:
# apt.llvm.org publishes no repository for Ubuntu 26.10 (stonking), and llvm.sh picks the
# repository of the running release. The 26.04 (resolute) packages install and run on 26.10,
# all but clangd (see below). The numbered suite is a daily build of the release branch
# (23.1.x); the unnumbered one would be LLVM's trunk.
# Change `resolute` to the base's codename once apt.llvm.org publishes it.
RUN sudo mkdir -p /etc/apt/keyrings \
    && sudo curl -fsSL https://apt.llvm.org/llvm-snapshot.gpg.key -o /etc/apt/keyrings/apt.llvm.org.asc \
    && sudo chmod 644 /etc/apt/keyrings/apt.llvm.org.asc \
    && printf 'Types: deb\nURIs: https://apt.llvm.org/resolute/\nSuites: llvm-toolchain-resolute-%s\nComponents: main\nSigned-By: /etc/apt/keyrings/apt.llvm.org.asc\n' \
       "${CLANG_VERSION}" | sudo tee /etc/apt/sources.list.d/llvm.sources

# Install Clang and the LLVM-related packages
RUN sudo install-packages \
    # Compiler, linker and debugger (with clangd, below, what llvm.sh installed)
    clang-${CLANG_VERSION} \
    lld-${CLANG_VERSION} \
    lldb-${CLANG_VERSION} \
    # Runtimes of the sanitizers and of -fprofile-instr-generate (llvm.sh had them as recommends)
    libclang-rt-${CLANG_VERSION}-dev \
    # Additional Clang tools (clang-scan-deps, etc.; clang-tidy is a package of its own)
    clang-tools-${CLANG_VERSION} \
    # Code formatter
    clang-format-${CLANG_VERSION} \
    # Modern C++ standard library
    libc++-${CLANG_VERSION}-dev \
    libc++abi-${CLANG_VERSION}-dev

# clangd from the clangd project's own release, statically linked: apt.llvm.org's resolute
# clangd-N needs resolute's Abseil (libabsl20260107), and Ubuntu 26.10 ships only a newer one.
# Drop this step for clangd-${CLANG_VERSION} in the list above once the base and the LLVM
# repository are the same Ubuntu release.
RUN wget -q https://github.com/clangd/clangd/releases/download/${CLANGD_VERSION}/clangd-linux-${CLANGD_VERSION}.zip \
    && sudo unzip -q clangd-linux-${CLANGD_VERSION}.zip -d /opt \
    && rm clangd-linux-${CLANGD_VERSION}.zip \
    && sudo ln -s /opt/clangd_${CLANGD_VERSION}/bin/clangd /usr/bin/clangd-${CLANG_VERSION} \
    && clangd-${CLANG_VERSION} --version

# Set default compilers
ENV CC=/usr/bin/gcc-${GCC_VERSION}
ENV CXX=/usr/bin/g++-${GCC_VERSION}

# Create convenient compiler aliases
RUN sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-${GCC_VERSION} 100 \
    && sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-${GCC_VERSION} 100 \
    && sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-${CLANG_VERSION} 100 \
    && sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-${CLANG_VERSION} 100 \
    && sudo update-alternatives --install /usr/bin/clangd clangd /usr/bin/clangd-${CLANG_VERSION} 100

# Install Kitware's prebuilt CMake
RUN wget -qO- https://github.com/Kitware/CMake/releases/download/v${CMAKE_VERSION}/cmake-${CMAKE_VERSION}-linux-x86_64.tar.gz \
    | sudo tar -xz --strip-components=1 -C /usr/local \
    && cmake --version

# Set a default CMake generator
ENV CMAKE_GENERATOR="Ninja Multi-Config"
