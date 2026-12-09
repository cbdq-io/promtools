# Changelog


## Unreleased

### Fix

* Bump the Python image from 3.14-alpine3.24 to 3.15-alpine3.25 (CVE-2026-140044) [Ben Dalling]

### Build

* Bump ghcr.io/devcontainers/features/python. [dependabot[bot]]

  Bumps ghcr.io/devcontainers/features/python from 1.8.1 to 1.8.2.

  ---
  updated-dependencies:
  - dependency-name: ghcr.io/devcontainers/features/python
    dependency-version: 1.8.2
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...


## 1.0.7 (2026-11-25)

### Fix

* Upgrade Alpine OpenSSL libraries to address CVEs. [Jim Loughlin]

### Build

* Bump cbdq-io/gitflow-action from 1.1.1 to 1.1.2. [dependabot[bot]]

  Bumps [cbdq-io/gitflow-action](https://github.com/cbdq-io/gitflow-action) from 1.1.1 to 1.1.2.
  - [Release notes](https://github.com/cbdq-io/gitflow-action/releases)
  - [Changelog](https://github.com/cbdq-io/gitflow-action/blob/develop/CHANGELOG.md)
  - [Commits](https://github.com/cbdq-io/gitflow-action/compare/1.1.1...1.1.2)

  ---
  updated-dependencies:
  - dependency-name: cbdq-io/gitflow-action
    dependency-version: 1.1.2
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...

* Bump cbdq-io/gitflow-action from 1.0.8 to 1.1.1. [dependabot[bot]]

  Bumps [cbdq-io/gitflow-action](https://github.com/cbdq-io/gitflow-action) from 1.0.8 to 1.1.1.
  - [Release notes](https://github.com/cbdq-io/gitflow-action/releases)
  - [Changelog](https://github.com/cbdq-io/gitflow-action/blob/develop/CHANGELOG.md)
  - [Commits](https://github.com/cbdq-io/gitflow-action/compare/1.0.8...1.1.1)

  ---
  updated-dependencies:
  - dependency-name: cbdq-io/gitflow-action
    dependency-version: 1.1.1
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...

* Bump ghcr.io/devcontainers/features/python. [dependabot[bot]]

  Bumps ghcr.io/devcontainers/features/python from 1.8.0 to 1.8.1.

  ---
  updated-dependencies:
  - dependency-name: ghcr.io/devcontainers/features/python
    dependency-version: 1.8.1
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...


## 1.0.6 (2026-11-05)

### Fix

* Exempted CVE-2026-114613 in .trivyignore with justification. [Jim Loughlin]

* Upgraded devcontainer to bookworm. [Jim Loughlin]

* Release/1.0.6. [James Loughlin]


## 1.0.5 (2026-10-14)

### Fix

* Bump Alpine from 3.23 to 3.24. [Ben Dalling]

* Resolve CVE-2026-85091. [Ben Dalling]

* Bump Prometheus version from 3.13.2 to 3.13.4. [Ben Dalling]


## 1.0.4 (2026-09-23)

### Fix

* Add vulnerabilities found in the base image to Trivy ignore. [Ben Dalling]

### Build

* Bump cbdq-io/gitflow-action from 1.0.7 to 1.0.8. [dependabot[bot]]

  Bumps [cbdq-io/gitflow-action](https://github.com/cbdq-io/gitflow-action) from 1.0.7 to 1.0.8.
  - [Release notes](https://github.com/cbdq-io/gitflow-action/releases)
  - [Changelog](https://github.com/cbdq-io/gitflow-action/blob/develop/CHANGELOG.md)
  - [Commits](https://github.com/cbdq-io/gitflow-action/compare/1.0.7...1.0.8)

  ---
  updated-dependencies:
  - dependency-name: cbdq-io/gitflow-action
    dependency-version: 1.0.8
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...


## 1.0.3 (2026-09-02)

### Fix

* Skip GitFlow and changelog workflows for dependabot PRs. [Ben Dalling]

* Resolve CVE-2026-11822 and CVE-2026-11824. [Ben Dalling]

### Build

* Bump cbdq-io/gitflow-action from 1.0.6 to 1.0.7. [dependabot[bot]]

  Bumps [cbdq-io/gitflow-action](https://github.com/cbdq-io/gitflow-action) from 1.0.6 to 1.0.7.
  - [Release notes](https://github.com/cbdq-io/gitflow-action/releases)
  - [Changelog](https://github.com/cbdq-io/gitflow-action/blob/develop/CHANGELOG.md)
  - [Commits](https://github.com/cbdq-io/gitflow-action/compare/1.0.6...1.0.7)

  ---
  updated-dependencies:
  - dependency-name: cbdq-io/gitflow-action
    dependency-version: 1.0.7
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...


## 1.0.2 (2026-08-12)

### Fix

* Acknowledge vulnerabilities in the base image. [Ben Dalling]

* Hadolint prefers UID over user name in Dockerfile. [Ben Dalling]

* Add basic instructions for creating a release. [Ben Dalling]

### Build

* Prometheus 3.14.0 is pre-release, using 3.13.2 instead. [Ben Dalling]

* Bump Prometheus image from 3.13.1 to 3.14.0. [Ben Dalling]


## 1.0.1 (2026-07-21)

### Build

* Bump Prometheus version from 3.12.0 to 3.13.1. [Ben Dalling]


## 1.0.0 (2026-06-30)

### Fix

* Bump Prometheus version from 3.11.3 to 3.12.0. [Ben Dalling]

* Update the version of the Git Flow workflow. [Ben Dalling]

### Build

* Bump actions/checkout from 6 to 7. [dependabot[bot]]

  Bumps [actions/checkout](https://github.com/actions/checkout) from 6 to 7.
  - [Release notes](https://github.com/actions/checkout/releases)
  - [Changelog](https://github.com/actions/checkout/blob/main/CHANGELOG.md)
  - [Commits](https://github.com/actions/checkout/compare/v6...v7)

  ---
  updated-dependencies:
  - dependency-name: actions/checkout
    dependency-version: '7'
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...

* Bump ghcr.io/devcontainers/features/docker-in-docker. [dependabot[bot]]

  Bumps ghcr.io/devcontainers/features/docker-in-docker from 3.0.1 to 3.1.0.

  ---
  updated-dependencies:
  - dependency-name: ghcr.io/devcontainers/features/docker-in-docker
    dependency-version: 3.1.0
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...


## 0.1.1 (2026-05-27)

### Fix

* Stop custom Prometheus config being overwritten. [Ben Dalling]


## 0.1.0 (2026-05-21)

### Features

* Minimum viable product. [Jim Loughlin]

### Fix

* Qualify container images to enable CD. [Ben Dalling]

### Build

* Bump ghcr.io/devcontainers/features/docker-in-docker. [dependabot[bot]]

  Bumps ghcr.io/devcontainers/features/docker-in-docker from 2.17.0 to 3.0.1.

  ---
  updated-dependencies:
  - dependency-name: ghcr.io/devcontainers/features/docker-in-docker
    dependency-version: 3.0.1
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...

* Add dev container. [Jim Loughlin]

### Continuous Integration

* Fix Git Flow GitHub workflow. [Ben Dalling]


