# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.10](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.6.9...v0.6.10) - 2026-12-31

### Other

- update Cargo.lock dependencies

## [0.6.9](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.6.8...v0.6.9) - 2026-12-23

### Other

- update Cargo.lock dependencies

## [0.6.8](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.6.7...v0.6.8) - 2026-12-18

### Other

- update Cargo.lock dependencies

## [0.6.7](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.6.6...v0.6.7) - 2026-12-16

### Other

- update Cargo.lock dependencies

## [0.6.6](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.6.5...v0.6.6) - 2026-12-08

### Other

- update Cargo.lock dependencies

## [0.6.5](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.6.4...v0.6.5) - 2026-12-07

### Other

- Update alpine Docker tag to v3.25
- Lock file maintenance (cargo)
- Update rust Docker tag to v1.100.1

## [0.6.4](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.6.3...v0.6.4) - 2026-11-20

### Other

- update Cargo.lock dependencies

## [0.6.3](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.6.2...v0.6.3) - 2026-11-16

### Other

- Make /run/containerd traversable on Bottlerocket
- Update rust Docker tag to v1.100.0

## [0.6.2](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.6.1...v0.6.2) - 2026-11-03

### Other

- standardize Renovate config

## [0.6.1](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.6.0...v0.6.1) - 2026-11-02

### Other

- Merge pull request #102 from MaterializeInc/renovate/openssl-0.x-lockfile
- Update kube

## [0.6.0](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.5.1...v0.6.0) - 2026-10-29

### Added

- [**breaking**] wait for the kubelet to be healthy after restarting it

### Other

- Update CONTRIBUTING.md for the Rust rewrite
- Remove configure-disks.sh shim
- Only trigger releases on changes to image inputs
- Group renovate updates
- Describe AKS Node Auto Provisioning support as a feature
- Backfill CHANGELOG history and curate 0.5.x entries

## [0.5.1](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.5.0...v0.5.1) - 2026-10-27

### Changed

- Update the alpine base image to 3.24 and tonistiigi/xx to 1.10.0.
- Update and pin GitHub Actions to commit digests.

## [0.5.0](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.4.2...v0.5.0) - 2026-10-27

### Added

- Support for AKS Node Auto Provisioning nodes, by merging swap settings into the kubelet config file passed via `KUBELET_CONFIG_FILE_FLAGS`.

### Changed

- Replace `serde_yaml` with `serde-saphyr`.
- Update the Rust toolchain image to 1.99.1 and other Rust dependencies.
- Release with release-plz.

### Security

- Update openssl to 0.10.81.

## [0.4.2](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.4.1...v0.4.2) - 2026-07-10

### Changed

- Raise swap device priority from 10 to 2048, so disk swap is preferred over Bottlerocket's default zram swap (priority 1024).
- Update the alpine base image to 3.23 and the Rust toolchain image to 1.91.1.

## [0.4.1](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.4.0...v0.4.1) - 2025-12-06

### Added

- Example manifests.

### Changed

- Give all swap devices the same priority, so the kernel uses them round-robin.

## [0.4.0](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.3.4...v0.4.0) - 2025-09-08

### Changed

- **Breaking:** the default taint key is now `startup-taint.cluster-autoscaler.kubernetes.io/disk-unconfigured` (previously `disk-unconfigured`), so the GCP cluster autoscaler will scale up nodes with the taint.

## [0.3.4](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.3.3...v0.3.4) - 2025-09-03

### Added

- Debug and trace logging for device discovery.

## [0.3.3](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.3.2...v0.3.3) - 2025-08-27

### Fixed

- Identifying disks that are not labeled as NVMe.

## [0.3.2](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.3.1...v0.3.2) - 2025-08-27

### Added

- Restart kubelet after enabling swap.

### Fixed

- Detect disks on newer GCP node types that include `nvme` in the device ID.

## [0.3.1](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.3.0...v0.3.1) - 2025-08-07

### Added

- Argument to enable swap on Bottlerocket.

## [0.3.0](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.2.0...v0.3.0) - 2025-08-06

### Added

- Bottlerocket bootstrap container support.

## [0.2.0](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.1.2...v0.2.0) - 2025-08-04

### Changed

- Rewrite in Rust, using the Kubernetes API directly instead of `kubectl`.
- Removing the taint is now optional.

### Added

- Swap support.
- Configurable sysctl values.
- A sleep command, to avoid the need for pause images.

## [0.1.2](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.1.1...v0.1.2) - 2025-04-28

### Added

- Azure support.

## [0.1.1](https://github.com/MaterializeInc/ephemeral-storage-setup-image/compare/v0.1.0...v0.1.1) - 2025-04-22

### Changed

- Docker image tags include the `v` prefix.

## [0.1.0](https://github.com/MaterializeInc/ephemeral-storage-setup-image/releases/tag/v0.1.0) - 2025-04-21

### Added

- Initial release: shell scripts to configure local disks and remove the node taint.
