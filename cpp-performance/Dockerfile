# The High-Performance and Low-Latency C++ workshop: the profilers and libraries its exercises
# measure with, on top of the compilers and Conan of trainiteu/cpp-conan.

FROM trainiteu/cpp-conan

ENV FLAMEGRAPH_DIR=/opt/FlameGraph
ENV GBENCH_COMPARE=/opt/benchmark/tools/compare.py
ENV TRACY_DIR=/opt/tracy
# Intel VTune's command line (`vtune`); see the VTune step below
ENV PATH="/opt/intel/oneapi/vtune/latest/bin64:${PATH}"

RUN sudo install-packages \
    linux-perf \
    ltrace \
    hyperfine \
    strace \
    heaptrack \
    libjemalloc2 \
    libtbb-dev \
    numactl \
    python3-numpy \
    python3-scipy \
    # Struct layout, padding and cache-line holes (pahole)
    dwarves \
    # CLANG_VERSION comes from trainiteu/cpp. clang-tidy is not part of clang-tools; llvm brings
    # llvm-mca (machine-code analysis) and llvm-profdata (the PGO exercise)
    clang-tidy-${CLANG_VERSION} \
    llvm-${CLANG_VERSION}

# linux-perf (Ubuntu 26.04 onwards) is perf without the wrapper that looks for the tools of the
# RUNNING kernel, which in a container is the host's or WSL2's and never the packaged one.
RUN perf --version

RUN sudo git clone --depth 1 https://github.com/brendangregg/FlameGraph ${FLAMEGRAPH_DIR} \
    && sudo git clone --depth 1 https://github.com/google/benchmark /opt/benchmark

# Tracy's client sources, which the exercises compile in. The profiler's GUI runs on the
# trainer's machine and connects to the container, so only the client is needed here. The
# version must match the GUI's, so it is pinned.
RUN sudo git clone --depth 1 --branch v0.15.0 https://github.com/wolfpld/tracy.git ${TRACY_DIR}

# Tracy's command-line tools, from the same release: tracy-monitor profiles a program that was not
# built with the client, tracy-capture records a client without the GUI, and tracy-csvexport
# prints the zones of a recording. The release's zip does not keep the executable bit.
RUN curl -fsSL -o /tmp/tracy.zip https://github.com/wolfpld/tracy/releases/download/v0.15.0/linux-0.15.0.zip \
    && sudo unzip -j /tmp/tracy.zip tracy-monitor tracy-capture tracy-csvexport -d /usr/local/bin \
    && sudo chmod +x /usr/local/bin/tracy-monitor /usr/local/bin/tracy-capture /usr/local/bin/tracy-csvexport \
    && rm /tmp/tracy.zip \
    && tracy-capture -h | head -1

# Intel VTune, from Intel's oneAPI apt repository. Its user-mode sampling (hotspots, threading)
# works anywhere; hardware event-based sampling (microarchitecture exploration, memory access)
# needs a native Linux host with the VTune sampling driver or perf events, so it does not work
# under WSL2 or Docker Desktop's VM.
RUN sudo mkdir -p /etc/apt/keyrings \
    && curl -fsSL https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB \
       | sudo gpg --dearmor -o /etc/apt/keyrings/intel-oneapi.gpg \
    && printf 'Types: deb\nURIs: https://apt.repos.intel.com/oneapi\nSuites: all\nComponents: main\nSigned-By: /etc/apt/keyrings/intel-oneapi.gpg\n' \
       | sudo tee /etc/apt/sources.list.d/intel-oneapi.sources \
    && sudo install-packages intel-oneapi-vtune \
    && vtune --version

# Google Benchmark, the version conanfile.txt of the exercises requires, prebuilt for both compilers: a
# container's first `conan install` then only writes the CMake files, and builds nothing.
# - RelWithDebInfo, because a profile without source lines is half a profile
# - Clang against libstdc++, as the slides were measured: std::experimental::simd is libstdc++'s
# - Clang 23 warns that benchmark.h's `__COUNTER__` is a C2y extension, and the library builds
#   with -Werror; the flag does not change the package id, so the exercises' install finds it
RUN conan install --requires=benchmark/1.9.4 -pr gcc16 -s build_type=RelWithDebInfo -b missing \
    && conan install --requires=benchmark/1.9.4 -pr clang23 -s build_type=RelWithDebInfo \
       -s compiler.libcxx=libstdc++11 -c tools.build:cxxflags='["-Wno-c2y-extensions"]' -b missing \
    && conan cache clean "*" --source --build --temp
