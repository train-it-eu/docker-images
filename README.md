# C++ Development Docker Images

These Docker images provide a complete C++ development environment optimized for GitHub Codespaces and VS Code.

## Image Hierarchy

```text
trainiteu/ubuntu:latest
└── trainiteu/cpp:latest
    └── trainiteu/cpp-conan:latest
        ├── trainiteu/mp-units:latest
        ├── trainiteu/irrlicht:latest
        └── trainiteu/cpp-performance:latest
```

Build an image and everything it depends on with `make <image>`, for example `make mp-units`.

## What's Included

### trainiteu/ubuntu

- Ubuntu 26.10 (Stonking) base, the release that packages the newest released GCC (16.2.0;
  26.04's `g++-16` is a trunk snapshot)
- Essential development tools
- Git, bash completion, development utilities
- Passwordless `sudo` for the `ubuntu` user

### trainiteu/cpp

- GCC 16 and Clang 23, always the newest releases, never a trunk snapshot
- Clang from apt.llvm.org's 26.04 repository (none exists for 26.10 yet), and clangd from the
  clangd project's release, as apt.llvm.org's needs a library 26.10 does not have
- CMake 4.4.4 (Kitware's prebuilt release)
- Debugging tools (gdb, valgrind)
- Code analysis (cppcheck)
- pipx for Python tool management

### trainiteu/cpp-conan

- Conan package manager
- Pre-configured with custom remotes
- Ready for C++ package management

### trainiteu/mp-units

- The mp-units compiler matrix: GCC 12-16 and Clang 16-18, 20, 21, 23 and 24, each Clang with
  its own libc++, set up by mp-units' `.devcontainer/setup_compilers.sh`
- A Conan profile for each of those compilers
- ProperDocs with Material for MkDocs and `mike` for the documentation
- pre-commit

### trainiteu/irrlicht

- OpenGL and X11 development libraries for the Irrlicht workshop
- Conan profiles switched to the GNU dialect of their standard (`cppstd=gnu23`)

### trainiteu/cpp-performance

- The tools of the High-Performance and Low-Latency C++ workshop: `perf`, `strace`, `ltrace`,
  `heaptrack`, `hyperfine`, jemalloc, TBB, `numactl`, `pahole`, `clang-tidy`, `llvm-mca` and
  `llvm-profdata` (valgrind comes from `trainiteu/cpp`)
- Tracy's command-line tools, v0.15.0: `tracy-monitor`, `tracy-capture`, `tracy-csvexport`; the
  Tracy GUI runs on the host
- Intel VTune's command line, `vtune`; hardware event-based sampling needs a native Linux host
- The FlameGraph scripts (`FLAMEGRAPH_DIR`) and Google Benchmark's `compare.py` (`GBENCH_COMPARE`)
- Google Benchmark and Tracy's client in the Conan cache, prebuilt for GCC 16 and Clang 23 (libstdc++), RelWithDebInfo
- `perf` is `linux-perf`, which works with any kernel, not `linux-tools-generic`, whose wrapper
  looks for the tools of the running kernel, which in a container is the host's
- Hardware counters work when the host kernel has them: native Linux does, WSL2 and Docker
  Desktop only when Hyper-V passes the PMU through

## Usage

### In GitHub Codespaces

1. Use `trainiteu/cpp-conan:latest`, or one of the images built on it, as your dev container image
2. Conan packages and profiles are stored in `~/.conan2`

### Custom Python Tools

```bash
pipx install <tool-name>

# Tools are installed to ~/.local/bin (already in PATH)
```

### Compiler Selection

```bash
# Default compilers
gcc --version    # GCC 16
g++ --version    # G++ 16
clang --version  # Clang 23

# Or use versioned names directly
gcc-16 --version
clang-23 --version
```

### CMake Usage

```bash
# Ninja Multi-Config is the default generator
cmake -B build
cmake --build build --config Release
```

## Environment Variables

- `CC=/usr/bin/gcc-16`
- `CXX=/usr/bin/g++-16`
- `CMAKE_GENERATOR=Ninja Multi-Config`
- `CONAN_HOME=~/.conan2`
- `PIPX_HOME=~/.pipx`
- `PIPX_BIN_DIR=~/.local/bin`
