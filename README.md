# LLVM Ports

This project ports the [LLVM Project](https://llvm.org/) to recent Debian
and Ubuntu releases.

If you are building software for distribution across a wide range of Linux
systems, including legacy ones, consider
[buildpack-deps](https://github.com/ZhongRuoyu/buildpack-deps).
It provides modern toolchains and build dependencies on systems with older
versions of glibc.

## Images

The ports are available as Docker images at
[Docker Hub](https://hub.docker.com/r/zhongruoyu/llvm-ports) and
[GitHub Container Registry](https://ghcr.io/zhongruoyu/llvm-ports).
They also come with the Debian/Ubuntu release's default
[GCC](https://gcc.gnu.org/), and the latest releases of
[GNU Binutils](https://www.gnu.org/software/binutils/) and
[CMake](https://cmake.org/).

Image tags use the format `version-codename`, where `version` is the LLVM
release version and `codename` is the Debian or Ubuntu release codename.
For example, `22-resolute` provides the latest LLVM 22 on Ubuntu 26.04
(Resolute Raccoon).

All images dynamically link the tools against the LLVM and Clang libraries.
The `version-slim-codename` tags remain available as compatibility aliases.
For example, `23-trixie` and `23-slim-trixie` refer to the same image.
The compatibility aliases may be removed in the future.

The following LLVM releases are available:

| LLVM release | versions as appeared in tags |
| ------------ | ---------------------------- |
| LLVM 23.1.8  | `23`, `23.1`, `23.1.8`       |
| LLVM 22.1.8  | `22`, `22.1`, `22.1.8`       |
| LLVM 21.1.8  | `21`, `21.1`, `21.1.8`       |
| LLVM 20.1.8  | `20`, `20.1`, `20.1.8`       |
| LLVM 19.1.7  | `19`, `19.1`, `19.1.7`       |
| LLVM 18.1.8  | `18`, `18.1`, `18.1.8`       |
| LLVM 17.0.6  | `17`, `17.0`, `17.0.6`       |
| LLVM 16.0.6  | `16`, `16.0`, `16.0.6`       |
| LLVM 15.0.7  | `15`, `15.0`, `15.0.7`       |
| LLVM 14.0.6  | `14`, `14.0`, `14.0.6`       |
| LLVM 13.0.1  | `13`, `13.0`, `13.0.1`       |

The following Debian/Ubuntu releases are available:

| Release                         | codename as appeared in tags |
| ------------------------------- | ---------------------------- |
| Debian 13 (Trixie)              | `trixie`                     |
| Debian 12 (Bookworm)            | `bookworm`                   |
| Ubuntu 26.04 (Resolute Raccoon) | `resolute`                   |
| Ubuntu 24.04 (Noble Numbat)     | `noble`                      |
| Ubuntu 22.04 (Jammy Jellyfish)  | `jammy`                      |

All images provide the [LLVM Core](https://llvm.org/) libraries,
[Clang](https://clang.llvm.org/),
[Extra Clang Tools](https://clang.llvm.org/extra/index.html),
[LLD](https://lld.llvm.org/), [LLDB](https://lldb.llvm.org/),
[MLIR](https://mlir.llvm.org/), [Polly](https://polly.llvm.org/),
[compiler-rt](https://compiler-rt.llvm.org/),
[libc++](https://libcxx.llvm.org/), [libc++ ABI](https://libcxxabi.llvm.org/),
libunwind, and [OpenMP](https://openmp.llvm.org/).

## License

This project is licensed under the [GPL-3.0 License](LICENSE).
