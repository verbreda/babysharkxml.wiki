# Building and Testing

BabySharkXML uses CMake and a C++20 compiler.

## Prerequisites

| Package | Purpose |
| --- | --- |
| `cmake` >= 3.13 | Build system |
| `g++` with C++20 | Compiler |
| `libc6-dev` | C library headers |
| `libpcap-dev` >= 1.5 | Capture (`pcap_set_immediate_mode`) |
| `libncurses-dev` >= 6.0 | Terminal user interface |
| `xxd` | Generates the embedded help text |
| `dpkg-dev` and `file` | Debian package generation (`dpkg-shlibdeps`) |
| `libcap2-bin` | Debian `setcap`/`getcap` used by the postinst |
| `cppcheck` | Static analysis script (optional for normal builds) |

On Debian or Ubuntu:

```bash
sudo apt-get install build-essential cmake xxd libpcap-dev libncurses-dev \
    libcap2-bin dpkg-dev file cppcheck
```

## Clone

The `pcap_iface_mgr` library is a git submodule:

```bash
git clone --recurse-submodules https://github.com/verbreda/babysharkxml.git
cd babysharkxml
git submodule update --init --recursive
```

## Build everything

```bash
./build_all.sh
```

This creates:

* `build/debug/babysharkxml`
* `build/release/babysharkxml`
* `build/release/babysharkxml_<version>_<arch>.deb`

The Debian package installs `/usr/sbin/babysharkxml`, parser/view XMLs under
`/usr/share/babysharkxml/configs`, and docs under
`/usr/share/doc/babysharkxml`. `CPACK_DEBIAN_PACKAGE_SHLIBDEPS` generates
runtime library dependencies from the linked binary.

## Manual build

```bash
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release
cmake --build build/release --parallel
cpack --config build/release/CPackConfig.cmake -G DEB
```

`CPACK_PACKAGE_DIRECTORY` is set to the build directory, so the `.deb` is
written under `build/release/` even when `cpack` is invoked from the project
root.

## CMake options

| Option | Default | Purpose |
| --- | --- | --- |
| `BABYSHARK_VERSION` | `1.0` | Numeric application/package version; optional leading `v` is stripped |
| `BABYSHARK_WERROR` | `OFF` | Treat compiler warnings as errors |
| `BABYSHARK_SANITIZE` | `OFF` | Build with AddressSanitizer and UBSan |
| `BABYSHARK_DEB_SETCAP` | `ON` | Include the Debian `postinst` that grants capture capabilities |
| `BUILD_TESTING` | `ON` | Build and register the regression tests |

Example with strict warnings and a release version:

```bash
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release \
    -DBABYSHARK_WERROR=ON -DBABYSHARK_VERSION=v1.2.3
```

## Tests

The tests are standalone executables registered with CTest; no external test
framework is needed:

```bash
cmake -S . -B build/debug -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=ON
cmake --build build/debug --parallel
ctest --test-dir build/debug --output-on-failure
```

Targets:

* `packet_regressions` (`tests/packet_tests.cpp`) — loads and validates the
  installed XML format configs, tests IGMPv3 and PTP formatting, parser
  length/type validation, IPv6 round trips, table config loading, capture
  filter validation, view-regex caching/order, duplicate-key and hash
  handling, and packet builder serialization.
* `signal_shutdown` (`tests/signal_tests.cpp`) — verifies self-pipe signal
  installation and consumption.
* `ui_geometry` (`tests/ui_geometry_tests.cpp`) — verifies chart geometry,
  clamping, and Y-axis auto-scaling for tiny terminals and high-rate series.

Core, pages, executable, and test targets compile with `-Wall -Wextra -Wvla`;
`BABYSHARK_WERROR=ON` promotes any warnings to errors.

## Static analysis

`scripts/run_cppcheck.sh` queries the active C++ compiler for its standard
include paths and runs cppcheck over `src` and `pages/src` with the repository
suppression list:

```bash
./scripts/run_cppcheck.sh
```

`cppcheck` is not required for a normal build.

## Sanitizers

```bash
cmake -S . -B build/sanitize \
    -DCMAKE_BUILD_TYPE=Debug \
    -DBUILD_TESTING=ON \
    -DBABYSHARK_SANITIZE=ON
cmake --build build/sanitize --parallel
ASAN_OPTIONS=detect_leaks=1 \
UBSAN_OPTIONS=print_stacktrace=1 \
ctest --test-dir build/sanitize --output-on-failure
```
