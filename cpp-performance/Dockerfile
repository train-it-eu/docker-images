# The High-Performance and Low-Latency C++ workshop: the profilers and libraries its exercises
# measure with, on top of the compilers and Conan of trainiteu/cpp-conan.

FROM trainiteu/cpp-conan

ENV FLAMEGRAPH_DIR=/opt/FlameGraph
ENV GBENCH_COMPARE=/opt/benchmark/tools/compare.py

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
    python3-scipy

# linux-perf (Ubuntu 26.04 onwards) is perf without the wrapper that looks for the tools of the
# RUNNING kernel, which in a container is the host's or WSL2's and never the packaged one.
RUN perf --version

RUN sudo git clone --depth 1 https://github.com/brendangregg/FlameGraph ${FLAMEGRAPH_DIR} \
    && sudo git clone --depth 1 https://github.com/google/benchmark /opt/benchmark

# Google Benchmark, the version exercises/conanfile.txt requires, prebuilt for both compilers: a
# container's first `conan install` then only writes the CMake files, and builds nothing.
# - RelWithDebInfo, because a profile without source lines is half a profile
# - Clang against libstdc++, as the slides were measured: std::experimental::simd is libstdc++'s
# - Clang 23 warns that benchmark.h's `__COUNTER__` is a C2y extension, and the library builds
#   with -Werror; the flag does not change the package id, so the exercises' install finds it
RUN conan install --requires=benchmark/1.9.4 -pr gcc16 -s build_type=RelWithDebInfo -b missing \
    && conan install --requires=benchmark/1.9.4 -pr clang23 -s build_type=RelWithDebInfo \
       -s compiler.libcxx=libstdc++11 -c tools.build:cxxflags='["-Wno-c2y-extensions"]' -b missing \
    && conan cache clean "*" --source --build --temp
