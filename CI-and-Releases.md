# CI and Releases

## GitHub Actions

The primary pipeline is `.github/workflows/ci.yml`. It runs on pushes, pull
requests, and manual `workflow_dispatch` runs. Jobs:

| Job | What it does |
| --- | --- |
| Build Debug | Configures with `BUILD_TESTING=ON` and `BABYSHARK_WERROR=ON`, builds, runs the packet, signal, and UI geometry CTest suites |
| Build Release | Configures with `BABYSHARK_WERROR=ON`, builds, creates the Debian package, runs `scripts/verify_deb.sh`, uploads the `.deb` artifact |
| Static analysis (cppcheck) | Installs cppcheck and runs `scripts/run_cppcheck.sh` |
| ASan/UBSan tests | Builds and runs tests with AddressSanitizer and UBSan; allowed to fail |

`scripts/verify_deb.sh` checks the Debian control metadata (`postinst`,
`libcap2-bin` dependency, no `-dev` dependency), extracts the package, verifies
the installed executable and config files under
`/usr/share/babysharkxml/configs`, checks that no transmit configs are
installed, and runs `babysharkxml --version`.

Additional behavior:

* Superseded runs on the same branch or pull request are cancelled.
* The release build uploads the `.deb` artifact.
* The sanitizer job uploads `LastTest.log` even on failure.

CI is visible at:

<https://github.com/verbreda/babysharkxml/actions/workflows/ci.yml>

## Release workflow

`.github/workflows/release.yml` runs when a tag matching `v*` is pushed. It:

1. Checks out the tag with submodules.
2. Strips the leading `v` from the tag and passes the value as
   `BABYSHARK_VERSION` to both configurations.
3. Builds and runs the tests with warnings as errors.
4. Builds the Release binary and Debian package.
5. Runs `scripts/verify_deb.sh`.
6. Publishes a GitHub Release (or uploads with `--clobber` if it already
   exists) and attaches the `.deb`.

The package filename uses the version from the tag, for example
`babysharkxml_1.2.3_amd64.deb`.

### Cutting a release

```bash
git checkout main
git pull
git tag -a v1.2.3 -m "BabySharkXML 1.2.3"
git push github v1.2.3
```

The tag push starts the release job. When it finishes, the package appears at:

```text
https://github.com/verbreda/babysharkxml/releases/tag/v1.2.3
```

## GitLab CI

`.gitlab-ci.yml` defines:

* **build-job** — Release CMake configuration with `BUILD_TESTING=ON` and
  `BABYSHARK_WERROR=ON`, builds and runs CTest, then builds the `.deb`.
* **static_analysis** — runs `scripts/run_cppcheck.sh`.
* **deploy-job** — placeholder for future deployment.

Submodules are fetched recursively.

## Local reproduction

Everything the pipelines do can be run locally:

```bash
cmake -S . -B build/release -DCMAKE_BUILD_TYPE=Release -DBABYSHARK_WERROR=ON
cmake --build build/release --parallel
cpack --config build/release/CPackConfig.cmake -G DEB
bash scripts/verify_deb.sh build/release/babysharkxml_*.deb

cmake -S . -B build/debug -DCMAKE_BUILD_TYPE=Debug -DBUILD_TESTING=ON
cmake --build build/debug --parallel
ctest --test-dir build/debug --output-on-failure
bash scripts/run_cppcheck.sh
```

See [Building and Testing](Building-and-Testing) for sanitizer and option
details.
