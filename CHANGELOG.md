# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [5.9.5] - 2026-12-15

### Changed
    - C SDK v27.5.3
    - remove doxygen optimization

## [5.9.4] - 2026-12-11

### Added
    - Apollo SDK (`APOLLO_SDK`)

### Changed
    - Bump C SDK to v27.5.2
    - Remove the unused ARM GCC/newlib multilibs, only keeping thumb/v6-m/nofp for Nano S (~770 MB smaller)
    - Build doxygen 1.9.8 from source without libclang, dropping the LLVM/clang 19 libraries pulled by the Debian package (~230 MB smaller)
    - All non Nano S SDK variables point to a single SDK checkout, without `.target` file (`TARGET` must be given)
    - Rust: bump cargo-ledger to 1.19.0 (`apollo` device)

### Removed
    - Coverity image

## [5.9.3] - 2026-12-09

### Changed
    - Bump C SDK to v27.5.1
    - Update ledgered to version 0.22.0

## [5.9.2] - 2026-12-08

### Changed
    - Bump C SDK to v27.5.0
    - Update ledgered to version 0.20.0

## [5.9.1] - 2026-12-04

### Changed
    - bump c sdk to v27.4.1

## [5.9.0] - 2026-12-04

### Changed
    - bump c sdk to v27.4.0
    - Rust: bump cargo-ledger to 1.18.0: apps are always built with the built-in Rust triples (thumbv6m-none-eabi for Nano X, thumbv8m.main-none-eabi for the other devices), `builtin_target` is no longer needed; `cargo ledger setup` installs only link_wrap.sh; new `cargo ledger test <device>` runs cargo test with the build flags and Speculos as runner

### Removed
    - Rust: the custom target specs of the devices (`--target=<device>`) are no longer installed: build with `cargo ledger build|clippy|check|test <device>`
    - Rust: the rustc wrapper passing -Zunstable-options for the custom target specs (added in 5.6.0)

## [5.8.2] - 2026-12-01

### Changed
    - bump c sdk to v27.3.1
    - enforcer.sh with support for cmake

## [5.8.1] - 2026-12-01

### Fixed
    - Rust: bump cargo-ledger to 1.17.1: in a workspace, `cargo ledger build|clippy|check` read the settings of the app package (the one of the current directory, else the only one with `[package.metadata.ledger]`) instead of the last workspace member, so that apps such as app-zcash use the built-in triple when they set `builtin_target = true`

## [5.8.0] - 2026-11-27

### Changed
    - update c sdk to v27.3.0
    - Rust: bump cargo-ledger to 1.17.0: `cargo ledger clippy <device>` and `cargo ledger check <device>` run cargo clippy / cargo check with the target and flags of `cargo ledger build` (custom target spec, or built-in triple for apps with `builtin_target = true`)

## [5.7.0] - 2026-11-26

### Changed
    - Bump LEDGER_SDK_SYS_VERSION to 1.19.0 (link_wrap.sh prints nothing when linking succeeds, from 1.18.3)
    - Rust: bump cargo-ledger to 1.16.0: apps can build with the built-in Rust triples by setting `builtin_target = true` in `[package.metadata.ledger]` (needs ledger_device_sdk 1.47.0 or later)

## [5.6.0] - 2026-11-24

### Added
    - Rust: rustc wrapper passing -Zunstable-options when building for a Ledger device, required by rustc from nightly-2026-09-15 to load the custom target specs

### Changed
    - Bump Rust nightly to nightly-2026-09-15 (Rust apps need ledger_device_sdk 1.45.0 or later)
    - update c sdk to v27.2.1

## [5.5.5] - 2026-11-17

### Changed
    - Bump cargo-ledger to 1.15.0
    - Install the Rust target specs and link_wrap.sh from the ledger_secure_sdk_sys 1.18.1 crate (LEDGER_SDK_SYS_VERSION) instead of the custom_target_nightly tag
    - update c sdk to v27.2.0

## [5.5.4] - 2026-11-04

### Changed
    - update c sdk to v27.1.7

## [5.5.3] - 2026-11-03

### Changed
    - update c sdk to v27.1.6

## [5.5.2] - 2026-10-28

### Changed
    - update c sdk to v27.1.5

## [5.5.1] - 2026-10-21

### Changed
    - update c sdk to v27.1.3

## [5.5.0] - 2026-10-14

### Added
    - C SDK as argument in Dockerfile/lite

## [5.4.9] - 2026-10-07

### Changed
    - update c sdk to v27.1.2

## [5.4.8] - 2026-09-29

### Changed
    - update c sdk to v27.1.1

## [5.4.7] - 2026-09-24

### Changed
    - update c sdk to v26.6.5

## [5.4.6] - 2026-09-24

### Changed
    - update c sdk to v26.6.4
    - update `enforcer.sh` to include `changelog` check

## [5.4.5] - 2026-09-18

### Changed
    - update c sdk to v26.6.3

## [5.4.4] - 2026-09-10

### Changed
    - Update for ledgered

## [5.4.3] - 2026-09-07

### Changed
    - update c sdk to v26.6.2

## [5.4.2] - 2026-09-02

### Changed
    - update c sdk

## [5.4.1] - 2026-08-19

### Changed
    - update rust sdk

## [5.4.0] - 2026-08-10

### Changed
    - Bump API_LEVEL_26 to v26.6.0 and apply it to all devices

### Added
    - New packages for Unit tests: lcov_cobertura, libjson-xs-perl and ruby

## [5.3.19] - 2026-08-05

### Changed
    - Bump image versions to please jfrog

## [5.3.18] - 2026-08-05

### Changed
    - Bump API_LEVEL_26 to v26.5.1 and apply it to all devices

## [5.3.17] - 2026-07-09

### Added
    - Pin scikit-build-core to 0.9.10 through a pip constraint applied to all images (B2CA-2754)

### Changed
    - Bump speculos to 0.26.10
    - Bump API_LEVEL_26 to v26.5.0 and apply it to all devices

## [5.3.16] - 2026-06-24

### Changed
    - Bump ledgerblue to 0.1.58
    - Bump API_LEVEL_26 to v26.4.0 and apply it to all devices

## [5.3.15] - 2026-06-22

### Changed
    - Bump API_LEVEL_26 to v26.3.0 and apply it to all devices

## [5.3.14] - 2026-06-16

### Changed
    - Use RUSTUP_TOOLCHAIN to override Rust toolchain

## [5.3.13] - 2026-06-15

### Changed
    - Optimized full/Dockerfile and dev-tools/Dockerfile

## [5.3.12] - 2026-06-11

### Changed
    - Bump cargo-ledger to 1.14.0
    - Bump ledgerblue to 0.1.57

## [5.3.11] - 2026-06-11

### Changed
    - Bump API_LEVEL_26 to v26.2.0 and apply it to all devices
    - Bump cargo-ledger to 1.13.1
    - remove unnecessary packages (wget, picolib) from lite image

## [5.3.10] - 2026-06-03

### Changed
    - Bump API_LEVEL_26 to v26.1.10 and apply it to all devices
    - Move curl in lite image

## [5.3.9] - 2026-06-02

### Changed
    - Bump API_LEVEL_26 to v26.1.9 and apply it to all devices

### Fix
    - fix scan-build (and scan-view) installation

## [5.3.8] - 2026-06-02

### Changed
    - Bump API_LEVEL_26 to v26.1.8 and apply it to all devices

## [5.3.7] - 2026-05-28

### Changed
    - Bump API_LEVEL_26 to v26.1.7 and apply it to all devices

## [5.3.6] - 2026-05-20

### Changed
    - Bump API_LEVEL_26 to v26.1.6 and apply it to all devices

## [5.3.5] - 2026-05-11

### Changed
    - Bump API_LEVEL_26 to v26.1.5 and apply it to all devices
    - Includes last Speculos version 0.26.8

## [5.3.4] - 2026-04-30

### Changed
    - Bump cargo-ledger (uses ledgerblue) and dismiss ledgerctl installation

## [5.3.3] - 2026-04-28

### Changed
    - Bump API_LEVEL_26 to v26.1.3 and apply it to all devices

## [5.3.2] - 2026-04-27

### Changed
    - Bump API_LEVEL_26 to v26.1.2 and apply it to all devices

## [5.3.1] - 2026-04-23

### Changed
    - Add libbsd-dev and pkg-config packages to lite container

### Fixed
    - Bump API_LEVEL_26 to v26.1.1 and apply it to all devices

## [5.3.0] - 2026-04-23

### Changed
    - Bump SDK version to v26.1.0 (API_LEVEL_26) and apply it for all devices
    - Include speculos latest version (0.26.5)

## [5.2.1] - 2026-04-20

### Changed
    - adding python3-venv in full/Dockerfile

## [5.2.0] - 2026-04-16

### Changed
    - Bump API_LEVEL_25 to v25.13.0 and apply it for all devices

## [5.1.7] - 2026-04-09

### Changed
    - Bump cargo-ledger

## [5.1.6] - 2026-04-09

### Changed
    - Bump ledgerwallet and update speculos version

## [5.1.5] - 2026-04-09

### Changed
    - Bump API_LEVEL_25 to v25.12.3 and apply it for all devices

## [5.1.4] - 2026-04-02

### Changed
    - Bump API_LEVEL_25 to v25.12.2 and apply it for all devices

## [5.1.3] - 2026-03-24

### Changed
    - Bump API_LEVEL_25 to v25.12.1 and apply it for all devices

## [5.1.2] - 2026-03-17

### Changed
    - Bump API_LEVEL_25 to v25.12.0 and apply it for all devices

## [5.1.1] - 2026-03-12

### Changed
    - Bump API_LEVEL_25 to v25.11.5 and apply it for all devices

## [5.1.0] - 2026-03-05

### Changed
    - Bump ledgerblue to 0.1.55 and ledgerwallet to 0.9.2: triggers update of
    Python protobuf package from 3.20.3 to 5.29.6,
    - Install python-is-python3 package: both python and python3 commands  launch the same version of python.

## [5.0.3] - 2026-02-20

### Changed
    - Bump API_LEVEL_25 to v25.11.4 and apply it for all devices

## [5.0.2] - 2026-02-17

### Changed
    - Bump API_LEVEL_25 to v25.11.3 and apply it for all devices

## [5.0.1] - 2026-02-06

### Changed
    - Bump API_LEVEL_25 to v25.11.2 and apply it for all devices

## [5.0.0] - 2026-01-23

### Changed
    - Call reusable workflow for building and publishing images

### Added
    - pre-commit with actionlint and hadolint checks

## [4.26.2] - 2026-01-21

### Fix
    - fix support for manifests with slip21 derivations in Rust apps

## [4.26.1] - 2026-01-09

### Fix
    - fix "no space left" issue in publish.yml

## [4.26.0] - 2026-01-08

### Changed
    - lite: Bump SDKs version

## [4.25.0] - 2025-12-10

### Changed
    - Bump Rust stable to 1.92
    - Bump Rust nightly to nightly-2025-12-05
    - Bump cargo-ledger to 1.12.0

## [4.24.1] - 2025-12-09

### Fix
    - Build speculos from sources
    - Bump speculos to 0.25.13

## [4.24.0] - 2025-12-08

### Changed
    - Bump speculos to 0.25.12
    - Add libvncserver-dev in dev-tools container (needed for VNC)
    - Bump API_LEVEL_25 to v25.10.0 and apply it for all devices 

## [4.23.0] - 2025-11-25

### Changed
    - Bump cargo-ledger version to 1.11.0
    - Bump ledgerwallet version to 0.5.5
    - Bump API_LEVEL_25 to v25.9.0 and apply it for all devices

## [4.22.0] - 2025-11-19

### Changed
    - Bump API_LEVEL_25 to v25.8.0 and apply it for all devices
    - Bump Speculos version to 0.25.9

## [4.21.1] - 2025-11-13

### Fixed
    - Fixed TLV library compilation issue

## [4.21.0] - 2025-11-6

### Changed
    - Bump cargo-ledger version to 1.9.2
    - Build Rust apps when non root user
    - Create a Python virtual env writable by any user

## [4.20.0] - 2025-11-4

### Changed
    - Bump API_LEVEL_24 to v24.8.0
    - Bump API_LEVEL_25 to v25.7.0

## [4.19.0] - 2025-10-17

### Changed
    - Bump speculos version to 0.25.8
    - Bump API_LEVEL_24 to v24.7.0
    - Bump API_LEVEL_25 to v25.6.0

## [4.18.0] - 2025-10-03

### Changed
    - Bump API_LEVEL_24 to v24.6.0
    - Bump API_LEVEL_25 to v25.5.0

## [4.17.0] - 2025-10-01

### Changed
    - Bump API_LEVEL_24 to v24.5.0

## [4.16.0] - 2025-10-01

### Changed
    - Bump API_LEVEL_24 to v24.4.0
    - Bump API_LEVEL_25 to v25.4.0
    - Bump speculos version to 0.25.7

## [4.15.0] - 2025-09-12

### Changed
    - Add semver python package (required for deployment pipeline)
    - Bump speculos version to 0.25.5

## [4.14.0] - 2025-09-04

### Changed
    - Bump API_LEVEL_24 to v24.3.0
    - Bump API_LEVEL_25 to v25.3.0
    - Bump speculos version to 0.25.4

## [4.13.0] - 2025-09-01

### Changed
    - Bump API_LEVEL_24 to v24.2.0
    - Bump API_LEVEL_25 to v25.2.0

## [4.12.0] - 2025-08-27

### Changed
    - Bump speculos version to 0.25.3
    - Bump cargo-ledger to 1.9.0 (apex_p support)
    - Bump ledgerwallet to 0.5.3 (apex_p and apex_m support)

## [4.11.0] - 2025-08-06

### Changed
    - Bump API_LEVEL_24 to v24.1.0
    - Bump API_LEVEL_25 to v25.1.0

## [4.10.0] - 2025-07-30

### Changed
    - Bump speculos version to 0.25.2
    - fix apex SDK env variable
    - Bump API_LEVEL_22 to v24.x.x

## [4.9.0] - 2025-07-18

### Changed
    - Bump speculos version to 0.25.1

### Added
    - Apex p target

## [4.8.0] - 2025-07-03

### Changed
    - Moved `jq` installation from `full` image to `lite` image
    - Bump API_LEVEL_22 to v22.14.0 (different NBGL fixes and improvements, new KeyUsage values for LedgerPKI)
    - Default SDK is now NanoS+

### Added
    - `picolib` to `lite` image

## [4.7.0] - 2025-06-02

### Changed
    - Add ninja-build to lite image
    - Bump cargo-ledger version
    - Bump speculos version to 0.22.0
    - Bump API_LEVEL_22 to v22.13.0 (different NBGL fixes and improvements, including Nano NBGL Home icon + make <use-case>)
    - Add `ledgered`

## [4.6.0] - 2025-05-19

### Changed
    - Bump API_LEVEL_22 to v22.12.0 (different NBGL fixes and improvements)

## [4.5.0] - 2025-04-30

### Changed
    - Bump API_LEVEL_22 to v22.11.0

## [4.4.0] - 2025-04-29

### Changed
    - Bump API_LEVEL_22 to v22.10.0

## [4.3.0] - 2025-04-28

### Changed
    - Bump API_LEVEL_22 to v22.9.0
    - Bump Speculos version to 0.21.2

## [4.2.0] - 2025-04-08

### Changed
    - Bump API_LEVEL_LNS to lns-2.1.0-v24.0
    - Bump API_LEVEL_22 to v22.8.0

## [4.1.0] - 2025-03-31

### Added
    - PyQt6 to dev-tools image

### Removed
    - PyQt5 from dev-tools image

### Changed
    - Bump Speculos version to 0.19.0

## [4.0.2] - 2025-03-28

### Changed
    - Moved jq installation from dev-tools to full image

## [4.0.1] - 2025-03-27

### Added
    - pkg-config in the dev-tools image

### Changed
    - Update SDK API_LEVEL_LNS to lns-2.1.0-v23.1

## [4.0.0] - 2025-03-27

### Changed
    - All images are now based on debian-slim

### Removed
    - legacy Ubuntu image
    - Ragger from the dev-tools image

## [3.56.0] - 2025-03-21

### Changed
    - Update SDK API_LEVEL_22 from v22.6.0 to v22.7.0
    - Bump Speculos version from 0.16.0 to 0.18.0
    - Bump Ragger version from 1.29.0 to 1.30.0

## [3.55.0] - 2025-03-05

### Changed
    - Update SDK API_LEVEL_22 from v22.5.0 to v22.6.0
    - Bump Speculos version from 0.15.0 to 0.16.0
    - Bump Ragger version from 1.27.1 to 1.29.0

## [3.54.0] - 2025-02-25

### Fixed
    - github issue with setuptools vs packaging versions

### Changed
    - Update API_LEVEL_22 to v22.5.0
    - Bump Ragger version

## [3.53.0] - 2025-02-25

### Changed
    - Bump Speculos version

## [3.52.0] - 2025-02-24

### Changed
    - Update API_LEVEL_22 to v22.4.0
    - Bump Speculos & Ragger versions

## [3.51.0] - 2025-02-19

### Changed
    - Update API_LEVEL_22 to v22.3.0 and API_LEVEL_LNS to lns-2.1.0-v23.0
    - Bump cargo-ledger in full and legacy

## [3.50.0] - 2025-02-03

### Changed
    - Update Rust nightly toolchain

## [3.49.0] - 2025-01-30

### Changed
    - Update version of setuptools
    - Bump all devices SDK versions

## [3.48.0] - 2025-01-27

### Changed
    - Bump Speculos & Ragger versions
    - Bump all devices SDK versions

## [3.47.0] - 2025-01-08

### Changed
    - Revert ledgerctl version

## [3.46.0] - 2025-01-02

### Changed
    - [full, legacy, dev-tools] Update Rust stable and nightly toolchains
    - Bump ledgerctl version
    - Bump cargo-ledger version

## [3.45.0] - 2024-12-17

### Changed
    - [full, legacy, dev-tools] Revert update Rust stable and nightly toolchains

## [3.44.0] - 2024-12-17

### Changed
    - [full, legacy, dev-tools] Update Rust stable and nightly toolchains

## [3.43.0] - 2024-12-09

### Changed
    - Bump ledgerwallet version

## [3.42.0] - 2024-11-28

### Changed
    - Bump Speculos version
    - Bump all devices SDK versions

## [3.41.0] - 2024-11-12

### Changed
    - Bump Speculos version

## [3.40.0] - 2024-10-29

### Fixed
    - Cleaned legacy notation for ENV instruction
    - Bump Flex and Stax SDK versions

## [3.39.0] - 2024-10-18

### Changed
    - Bump Flex and Stax SDK versions

## [3.38.0] - 2024-10-03

### Added
    - New script to call guideline enforcer from ledger-app-worflow

### Changed
    - Bump Speculos & Ragger versions
    - Bump Flex and Stax SDK versions

## [3.37.0] - 2024-09-30

### Changed
    - Bump Flex and Stax SDK versions

## [3.36.0] - 2024-09-09

### Changed
    - Bump Flex and Stax SDK versions

## [3.35.0] - 2024-09-09

### Changed
    - Bump Flex and Stax SDK versions
    - Bump ledgerctl version

## [3.34.0] - 2024-08-13

### Changed
    - Bump Speculos version
    - Bump Flex and Stax SDK versions

## [3.33.0] - 2024-07-30

### Changed
    - Bump cargo-ledger version

## [3.32.0] - 2024-07-30

### Changed
    - Bump Ragger version
    - Bump cargo-ledger version

## [3.31.0] - 2024-07-25

### Changed
    - Bump Flex and Stax SDK versions

## [3.30.0] - 2024-07-17

### Changed
    - Bump all devices SDK version

## [3.29.0] - 2024-07-16

### Changed
    - Bump Flex and Stax SDK versions
    - Bump Ragger version

## [3.28.0] - 2024-07-11

### Changed
    - Bump Flex and Stax SDK versions
    - Bump Ragger version

## [3.27.0] - 2024-07-04

### Changed
    - dev-tools : bump Speculos and Ragger versions

## [3.26.0] - 2024-07-03

### Changed
    - Bump Flex and Stax SDK versions

## [3.25.2] - 2024-06-19

### Changed
    - Bump Speculos and Ragger versions

## [3.25.1] - 2024-06-14

### Changed
    - Bump Flex SDK version

## [3.25.0] - 2024-06-12

### Changed
    - Bump all devices SDK version

## [3.24.3] - 2024-06-04

### Changed
    - full: Bump cargo-ledger version to 1.4.1

## [3.24.2] - 2024-05-27

### Changed
    - full: Bump cargo-ledger version to 1.4.0 and ledgerwallet version to 0.5.0.

## [3.24.1] - 2024-05-24

### Changed
    - legacy: Declare missing FLEX_SDK

## [3.24.0] - 2024-05-21

### Changed
    - lite: Bump Ledgerblue version to 0.1.54

## [3.23.0] - 2024-05-15

### Changed
    - Bump all devices SDK version
    - dev-tools: Bump Ragger version to 1.19.0 and Speculos to 0.9.1 (enabling Flex swipe)

## [3.22.1] - 2024-05-15

### Fixed
    - Unit tests regression (lcov)

## [3.22.0] - 2024-05-13

### Changed
    - Bump LNS to lns-2.1.0-v20.0

## [3.21.0] - 2024-04-23

### Changed
    - Bump all devices SDK version

## [3.20.0] - 2024-04-12

### Changed
    - Bump Flex SDK version
    - dev-tools: Bump Ragger version to 1.18.0 (enabling Flex testing) and Speculos to 0.8.6

## [3.19.0] - 2024-04-03

### Added
    - Flex target

### Changed
    - dev-tools: Bump Ragger version to 1.16+

## [3.18.0] - 2024-03-27

### Changed
    - Bump SDK versions with last patchs
    - dev-tools: Bump Ragger version to 1.16.0

## [3.17.0] - 2024-02-21

### Changed
    - Bump Stax SDK version to target stax_1.4.0-rc2
    - Bump SDK version with last patchs
    - dev-tools: Bump Ragger version to 1.14.4

## [3.16.1] - 2024-02-09

### Changed
    - [dev-tools] : specify latest version of Ragger.

## [3.16.0] - 2024-02-08

### Changed
    - Bump Nano S SDK version

## [3.15.1] - 2024-02-05

### Changed
    - [full, legacy, dev-tools] Bump cargo-ledger version (1.3.0)

## [3.15.0] - 2024-01-25

### Changed
    - Bump SDK versions

## [3.14.0] - 2024-01-23

### Changed
    - [full, legacy, dev-tools] Default Rust toolchain set to stable 1.75.0

## [3.13.0] - 2024-01-18

### Changed
    - [legacy] Install proper ARM toolchain with regards to current arch (amd64 or arm64)
    - [full, legacy, dev-tools] Update Rust nightly in full and legacy containers

## [3.12.3] - 2024-01-15
    - Update cargo-ledger to version 1.2.3

## [3.12.2] - 2024-01-11

### Changed
    - Add force rebase workflow

## [3.12.1] - 2024-01-11

### Changed
    - Update cargo-ledger

## [3.12.0] - 2024-01-10

### Changed
    - Bump Nano S + SDK version for OS 1.1.1 support

## [3.11.1] - 2024-01-03

### Changed
    - Bump tj-actions/changed-files from 33 to 41 in .github/workflows

## [3.11.0] - 2023-12-11

### Added
    - Add ledgerctl to full and legacy images so that we can use cargo ledger sideload and apdu dump features.

### Changed
    - Lock installed version of cargo-ledger in full and legacy images.
    - Bump Stax SDK version in lite image.

## [3.10.2] - 2023-12-07

### Changed
    - Bump LNS+ SDK version

## [3.10.1] - 2023-12-07

### Changed
    - Bump SDK versions

## [3.10.0] - 2023-12-07

### Changed
    - Bump SDK versions

## [3.9.2] - 2023-11-30

### Changed
    - Configure cargo to use sparse registry protocol to gather dependencies during a build (faster)

## [3.9.1] - 2023-11-17

### Changed
    - Update NanoX target to last prod OS - no API_LEVEL change
    - Bump cargo ledger version to 1.1.1

## [3.9.0] - 2023-10-25

### Added
    - Add a Cargo config global file in full image

## [3.8.0] - 2023-10-09

### Added
    - Add `jq` to lite image

## [3.7.0] - 2023-10-09

### Changed
    - Bump SDK versions

## [3.6.0] - 2023-10-03

### Added
    - Add `cargo ledger setup` step in full/legacy images so users don't have to do it.

### Changed
    - Update curl installation step in full image (work around of https://github.com/curl/curl/issues/11917).
    - Remove curl installation from dev-tools image (already installed in full image).

## [3.5.0] - 2023-09-18

### Changed
    - Use Rust nightly toolchain as default

## [3.4.0] - 2023-09-15

### Changed
    - Bump Stax SDK versions
    - Bump Rust stable version to 1.72.0

### Added
    - cargo-ledger version 1.1.0
    - llvm15 tools

## [3.3.0] - 2023-09-01

### Changed
    - Bump SDK versions

## [3.2.9] - 2023-08-18

### Changed
    - Bump SDK versions

## [3.2.8] - 2023-08-09

### Fixed
    - devtools: removed the Python dependencies deletion
    - README: more instructions on Boilerplate testing

## [3.2.7] - 2023-08-09

### Changed
    - Add mesa-dri-gallium package to dev-tools docker

## [3.2.6] - 2023-08-02

### Changed
    - Use directly pypi.org instead of test.pypi.org for Ragger

## [3.2.5] - 2023-07-28

### Changed
    - Bump NanoX & Stax SDK versions

## [3.2.4] - 2023-07-21

### Changed
    - devtools : keep musl-dev and install curl for cargo ledger compatibility.

### Fixed
    - CI : search if last changelog version exists in tags of all pushed images (full, legacy, lite, dev-tools), not just app-builder.

## [3.2.3] - 2023-07-07

### Changed
    - Add fonts to devtools image so that fonts in Qt apps are properly displayed.

## [3.2.2] - 2023-06-29

### Changed
    - Bump NanoX SDK version

## [3.2.1] - 2023-06-27

### Changed
    - Add gzip package for Lcov

## [3.2.0] - 2023-06-23

### Changed
    - Bump SDK versions

## [3.1.0] - 2023-06-19

### Changed
    - Legacy image : Rust : freeze stable version and add nightly version. Add rust-src for nightly version.

## [3.0.0] - 2023-06-19

### Changed
    - Full image : Rust : freeze stable version and add nightly version. Add rust-src for nightly version.
    - Add changelog file.
