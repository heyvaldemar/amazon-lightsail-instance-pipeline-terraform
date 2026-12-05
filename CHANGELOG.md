# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

_(no unreleased changes yet)_

## [1.2.10] - 2026-12-05

### Changed

- **`hashicorp/aws` 6.74.0 → 6.75.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.17` was rebuilt upstream**; the pin moved from `sha256:6e9c1e647c31…` to `sha256:6d6999dfef9c…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.2.9] - 2026-11-28

### Changed

- **`hashicorp/aws` 6.73.0 → 6.74.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

## [1.2.8] - 2026-11-13

### Changed

- **`hashicorp/aws` 6.72.0 → 6.73.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.17` was rebuilt upstream**; the pin moved from `sha256:a5d5a5a892c9…` to `sha256:6e9c1e647c31…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.2.7] - 2026-11-06

### Changed

- **`hashicorp/aws` 6.71.0 → 6.72.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

## [1.2.6] - 2026-10-30

### Changed

- **`hashicorp/aws` 6.70.0 → 6.71.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.17` was rebuilt upstream**; the pin moved from `sha256:4d1b496a256f…` to `sha256:a5d5a5a892c9…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.2.5] - 2026-10-23

### Changed

- **`hashicorp/aws` 6.69.1 → 6.70.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.
- **Terraform 1.16 → 1.17 in CI.** The same binary that formats, validates and lints this configuration; `terraform validate` ran against it before this landed.

### Security

- **`hashicorp/terraform:1.16` was rebuilt upstream**; the pin moved from `sha256:bfffc1ded5fb…` to `sha256:c9c77f5b9820…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.2.4] - 2026-10-16

### Changed

- **`hashicorp/aws` 6.68.0 → 6.69.1.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.16` was rebuilt upstream**; the pin moved from `sha256:c7926feace05…` to `sha256:bfffc1ded5fb…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.2.3] - 2026-10-13

### Changed

- **`hashicorp/aws` 6.67.0 → 6.68.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Fixed

- **`update.sh` stops on a `.tfvars` it cannot read, before the checkout.** Every value in it used to read as missing; now it names the file, its owner and mode, and changes nothing.

## [1.2.2] - 2026-10-02

### Changed

- **`hashicorp/aws` 6.66.0 → 6.67.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.16` was rebuilt upstream**; the pin moved from `sha256:985cdc6c1d9b…` to `sha256:c7926feace05…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.2.1] - 2026-09-28

### Changed

- **`hashicorp/aws` 6.65.0 → 6.66.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.16` was rebuilt upstream**; the pin moved from `sha256:c9a9d991c113…` to `sha256:985cdc6c1d9b…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.2.0] - 2026-09-26

### Added

- **A test of what the configuration promises, and proof that the test can fail.** `tests/posture.tftest.hcl` plans the configuration with its default variables against mocked providers and makes 10 assertions about what it would build; `tests/plant_violations.py` breaks them 8 ways on a copy and requires the test to notice each. Both run in CI on every push. The README's Testing section also lists, plainly, what the defaults do not promise.

## [1.1.4] - 2026-09-18

### Changed

- **`hashicorp/aws` 6.64.0 → 6.65.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

### Security

- **`hashicorp/terraform:1.16` was rebuilt upstream**; the pin moved from `sha256:c3308fcbb530…` to `sha256:c9a9d991c113…`. Same version, same tag, a rebuilt binary — the one that formats, validates and lints this configuration.

## [1.1.3] - 2026-09-14

### Changed

- **`hashicorp/random` 3.9.0 → 3.9.1.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.
- **`hashicorp/local` 2.9.0 → 2.9.1.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.
- **`hashicorp/aws` 6.63.0 → 6.64.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

## [1.1.2] - 2026-09-09

### Changed

- **Terraform 1.10 → 1.16 in CI.** The same binary that formats, validates and lints this configuration; `terraform validate` ran against it before this landed.

## [1.1.1] - 2026-09-09

### Changed

- **`hashicorp/aws` 6.62.0 → 6.63.0.** The constraint and the lockfile moved together, and the lockfile carries all four platforms it covered before. `terraform validate` ran against the new provider before this landed — that is what catches an argument it renamed or removed.

## [1.1.0] - 2026-09-08

### Added

- **`update.sh`: move between release tags, then plan.** It updates to the latest release (a combination this repository's CI has formatted, initialised, validated and linted), refuses to cross a major version unattended, refuses to run over local changes, and names any variable that became required since your version before anything has moved. It never applies: it prints the plan and stops, because applying against live infrastructure is a decision.
- **A daily freshness check on every pin.** Each provider in `.terraform.lock.hcl` is compared against the registry, both pinned CI images against what their tags resolve to now, and the Terraform line against the latest release. A provider that moved is a provider whose new and removed arguments this configuration has not been validated against yet.

## [1.0.0] - 2026-09-02

First semver release. Brings this configuration to the fleet standard.

### Changed

- `required_version` relaxed from an exact `1.9.2` pin (which rejected
  every other Terraform binary) to `>= 1.9.2, < 2.0.0`.
- AWS provider constraint moved to `~> 6.62.0`; personal domain
  defaults replaced with `example.com` placeholders.

### Added

- **`.terraform.lock.hcl`** locking every provider to exact builds and
  checksums for four platforms.
- **Terraform Verification workflow**: `fmt -check`, `init
  -lockfile=readonly`, `validate`, `tflint`, actionlint, on every push,
  pull request, and weekly.
- MIT `LICENSE`, `SECURITY.md`, and a README that says what gets
  created, what must be changed before the first apply, and what CI
  does and does not prove.

[Unreleased]: https://github.com/heyvaldemar/amazon-lightsail-instance-pipeline-terraform/compare/v1.1.4...HEAD
[1.1.4]: https://github.com/heyvaldemar/amazon-lightsail-instance-pipeline-terraform/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/heyvaldemar/amazon-lightsail-instance-pipeline-terraform/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/heyvaldemar/amazon-lightsail-instance-pipeline-terraform/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/heyvaldemar/amazon-lightsail-instance-pipeline-terraform/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/heyvaldemar/amazon-lightsail-instance-pipeline-terraform/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/amazon-lightsail-instance-pipeline-terraform/releases/tag/v1.0.0
