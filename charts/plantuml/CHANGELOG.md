# PlantUML Helm Chart Changelog

> [!NOTE]
> All notable changes to this project will be documented in this file; the format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
>
> For the _PlantUML_ release changelog please see the [changes on the website](https://plantuml.com/changes).

<!--
### Added - For new features.
### Changed - For changes in existing functionality.
### Deprecated - For soon-to-be removed features.
### Removed - For now removed features.
### Fixed - For any bug fixes.
### Security - In case of vulnerabilities.
-->

## [UNRELEASED]

## [v3.50.0] - 2026-11-30

### Changed

- Update the _PlantUML_ OCI image to [v1.2026.10](https://github.com/plantuml/plantuml-server/releases/tag/v1.2026.10). ([#1424](https://github.com/stevehipwell/helm-charts/pull/1424)) @stevehipwell

## [v3.49.0] - 2026-09-08

### Changed

- Update the _PlantUML_ OCI image to [v1.2026.8](https://github.com/plantuml/plantuml-server/releases/tag/v1.2026.8). ([#1408](https://github.com/stevehipwell/helm-charts/pull/1408)) @stevehipwell

## [v3.48.0] - 2026-06-12

### Changed

- Update the _PlantUML_ OCI image to [v1.2026.6](https://github.com/plantuml/plantuml-server/releases/tag/v1.2026.6). ([#1382](https://github.com/stevehipwell/helm-charts/pull/1382)) @stevehipwell

## [v3.47.0] - 2026-06-12

### Changed

- Update the _PlantUML_ OCI image to [v1.2026.5](https://github.com/plantuml/plantuml-server/releases/tag/v1.2026.5). ([#1381](https://github.com/stevehipwell/helm-charts/pull/1381)) @stevehipwell

## [v3.46.0] - 2026-04-21

### Added

- Add optional `HTTPRoute` resource support via the new `httpRoute` values. ([#1374](https://github.com/stevehipwell/helm-charts/pull/1374)) @stevehipwell

### Changed

- Update the _PlantUML_ OCI image to [v1.2026.3](https://github.com/plantuml/plantuml-server/releases/tag/v1.2026.3). ([#1377](https://github.com/stevehipwell/helm-charts/pull/1377)) @stevehipwell

## [v3.45.0] - 2026-03-30

### Changed

- Update the _PlantUML_ OCI image to [v1.2026.2](https://github.com/plantuml/plantuml-server/releases/tag/v1.2026.2). ([#1347](https://github.com/stevehipwell/helm-charts/pull/1347)) _@stevehipwell_

## [v3.44.0] - 2026-02-09

### Changed

- Update the _PlantUML_ OCI image to [v1.2026.1](https://github.com/plantuml/plantuml-server/releases/tag/v1.2026.1). ([#1327](https://github.com/stevehipwell/helm-charts/pull/1327)) _@stevehipwell_

## [v3.43.0] - 2026-01-21

### Added

- Add support to explicitly set the `automountServiceAccountToken` field on the pod via the `automountServiceAccountToken` value.([#1296](https://github.com/stevehipwell/helm-charts/pull/1296)) _@stevehipwell_

### Changed

- Update the _PlantUML_ OCI image to [v1.2026.0](https://github.com/plantuml/plantuml-server/releases/tag/v1.2026.0). ([#1315](https://github.com/stevehipwell/helm-charts/pull/1315)) _@stevehipwell_

## [v3.42.0] - 2025-11-28

### Changed

- Update the _PlantUML_ OCI image to [v1.2025.10](https://github.com/plantuml/plantuml-server/releases/tag/v1.2025.10). ([#1289](https://github.com/stevehipwell/helm-charts/pull/1289)) _@stevehipwell_

## [v3.41.0] - 2025-10-07

### Changed

- Update the _PlantUML_ OCI image to [v1.2025.8](https://github.com/plantuml/plantuml-server/releases/tag/v1.2025.8). ([#1271](https://github.com/stevehipwell/helm-charts/pull/1271)) _@stevehipwell_

## [v3.40.0] - 2025-09-11

### Changed

- Update the _PlantUML_ OCI image to [v1.2025.7](https://github.com/plantuml/plantuml-server/releases/tag/v1.2025.7). ([#1252](https://github.com/stevehipwell/helm-charts/pull/1252)) _@stevehipwell_

## [v3.39.0] - 2025-07-15

### Changed

- Update the _PlantUML_ OCI image to [v1.2025.4](https://github.com/plantuml/plantuml-server/releases/tag/v1.2025.4). ([#1213](https://github.com/stevehipwell/helm-charts/pull/1213)) _@stevehipwell_

## [v3.38.0] - 2025-05-04

### Added

- Add support for configuring the CA certs image via the `caCerts.image` value. ([#1196](https://github.com/stevehipwell/helm-charts/pull/1196)) _@stevehipwell_

### Changed

- Update the _PlantUML_ OCI image to [v1.2025.3](https://github.com/plantuml/plantuml-server/releases/tag/v1.2025.3). ([#1196](https://github.com/stevehipwell/helm-charts/pull/1196)) _@stevehipwell_
- Update default image for CA certs to `docker.io/eclipse-temurin:17-jdk`. ([#1196](https://github.com/stevehipwell/helm-charts/pull/1196)) _@stevehipwell_

### Fixed

- Fix incorrect volume mount path for CA certs (issue [#1195](https://github.com/stevehipwell/helm-charts/issues/1195)). ([#1196](https://github.com/stevehipwell/helm-charts/pull/1196)) _@stevehipwell_

## [v3.37.0] - 2025-03-10

### Added

- Added support for setting the `path` value for the `Ingress` via the `ingress.path` value. ([#1125](https://github.com/stevehipwell/helm-charts/pull/1125)) _@ChaosKid42_
- Added default value for `_JAVA_OPTIONS` to set `java.util.prefs.systemRoot` & `java.util.prefs.userRoot` to the temp dir. ([#1142](https://github.com/stevehipwell/helm-charts/pull/1142)) _@stevehipwell_

### Changed

- Updated the _PlantUML_ OCI image to [v1.2025.2](https://github.com/plantuml/plantuml-server/releases/tag/v1.2025.2). ([#1142](https://github.com/stevehipwell/helm-charts/pull/1142)) _@stevehipwell_

## [v3.36.0] - 2025-01-08

### Changed

- Updated the _PlantUML_ OCI image to [v1.2025.0](https://github.com/plantuml/plantuml-server/releases/tag/v1.2025.0). ([#1105](https://github.com/stevehipwell/helm-charts/pull/1105)) _@stevehipwell_

## [v3.35.0] - 2024-11-20

### Changed

- Updated the _PlantUML_ OCI image to [v1.2024.8](https://github.com/plantuml/plantuml-server/releases/tag/v1.2024.8).

## [v3.34.0] - 2024-09-10

### Added

- Added support for setting the `unhealthyPodEvictionPolicy` value for the `PodDisruptionBudget` via the `podDisruptionBudget.unhealthyPodEvictionPolicy` value on _Kubernetes_ `1.27` or higher clusters.

### Changed

- Updated the _PlantUML_ OCI image to [v1.2024.7](https://github.com/plantuml/plantuml-server/releases/tag/v1.2024.7).

## [v3.33.0] - 2024-07-08

### Changed

- Updated the _PlantUML_ OCI image to [v1.2024.6](https://github.com/plantuml/plantuml-server/releases/tag/v1.2024.6).

## [v3.32.0] - 2024-05-30

### Changed

- Updated the _PlantUML_ OCI image to [v1.2024.5](https://github.com/plantuml/plantuml-server/releases/tag/v1.2024.5).
- Switched to using the port name for ingress.

## [v3.31.0] - 2024-04-09

### Changed

- Updated the _PlantUML_ OCI image to [v1.2024.4](https://github.com/plantuml/plantuml-server/releases/tag/v1.2024.4).

## [v3.30.0] - 2024-02-16

### Changed

- Updated the _PlantUML_ OCI image to [v1.2024.3](https://github.com/plantuml/plantuml-server/releases/tag/v1.2024.3).

## [v3.29.0] - 2024-02-16

### Changed

- Updated the _PlantUML_ OCI image to [v1.2024.2](https://github.com/plantuml/plantuml-server/releases/tag/v1.2024.2).

## [v3.28.0] - 2024-02-12

### Changed

- Updated the _PlantUML_ OCI image to [v1.2024.1](https://github.com/plantuml/plantuml-server/releases/tag/v1.2024.1).

## [v3.27.0] - 2023-12-13

### Added

- Added `serviceAccount.labels` value.
- Added support for configuring `HorizontalPodAutoscaler` behaviour with the `autoscaling.behavior` value.
- Added `autoscaling.metrics` value to replace the deprecated `autoscaling.targetCPUUtilizationPercentage` & `autoscaling.targetMemoryUtilizationPercentage` values.
- Added `podDisruptionBudget` value to replace the deprecated `maxUnavailable` variable.

### Changed

- Updated the _PlantUML_ OCI image to [v1.2023.13](https://github.com/plantuml/plantuml-server/releases/tag/v1.2023.13).
- Changed the pod security policy defaults.
- Changed the PlantUML container security policy defaults.
- Changed the CA certificates init container security policy.

### Deprecated

- Deprecated `autoscaling.targetCPUUtilizationPercentage` value.
- Deprecated `autoscaling.targetMemoryUtilizationPercentage` value.
- Deprecated `podDisruptionBudget` value.

## [v3.26.0] - 2023-10-25

### Changed

- Updated the _PlantUML_ OCI image to [v1.2023.12](https://github.com/plantuml/plantuml-server/releases/tag/v1.2023.12).

## [v3.25.0] - 2023-07-20

### Changed

- Updated the _PlantUML_ OCI image to [v1.2023.10](https://github.com/plantuml/plantuml-server/releases/tag/v1.2023.10).

## [v3.24.1] - 2023-07-13

### Fixed

- Fixed incorrect `PodDisruptionBudget` API version for Kubernetes v1.25+.

## [v3.24.0] - 2023-05-23

### Changed

- Updated the _PlantUML_ OCI image to [v1.2023.8](https://plantuml.com/changes) ([GH](https://github.com/plantuml/plantuml-server/releases/tag/v1.2023.7)).

## [v3.23.0] - 2023-05-16

### Changed

- Updated the _PlantUML_ OCI image to [v1.2023.7](https://plantuml.com/changes) ([GH](https://github.com/plantuml/plantuml-server/releases/tag/v1.2023.7)).

## [v3.22.0] - 2023-04-25

### Changed

- Updated the _PlantUML_ image to [v1.2023.6](https://plantuml.com/changes) ([GH](https://github.com/plantuml/plantuml-server/releases/tag/v1.2023.6)).

## [v3.21.0] - 2023-04-12

### Added

- Added support for `topologySpreadConstraints` with a default `labelSelector` for the release pods.
- Added a default `labelSelector` for the release pods to `affinity.podAffinity` & `affinity.podAntiAffinity`.

### Changed

- Updated the _PlantUML_ image to [v1.2023.5](https://plantuml.com/changes) ([GH](https://github.com/plantuml/plantuml-server/releases/tag/v1.2023.5)).

## [v3.20.0] - 2023-01-30

### Changed

- Updated the _PlantUML_ image to [v1.2023.1](https://plantuml.com/changes) ([GH](https://github.com/plantuml/plantuml-server/releases/tag/v1.2023.1)).

## [v3.19.1] - 2023-01-19

### Fixed

- Fixed a bug in the default security context implementation.

## [v3.19.0] - 2023-01-19

### Added

- Added an empty directory at `/tmp/jetty` to support using a read-only root file system.

### Changed

- Changed the default pod security context to run as non-root with a read-only root file system.

## [v3.18.0] - 2023-01-13

### Added

- Added support for `terminationGracePeriodSeconds`.

### Changed

- Updated the _PlantUML_ image to [v1.2023.0](https://plantuml.com/changes) ([GH](https://github.com/plantuml/plantuml-server/releases/tag/v1.2023.0)).

## [v3.17.0] - 2022-12-08

### Changed

- Updated the _PlantUML_ image to [v1.2022.14](https://plantuml.com/changes) ([GH](https://github.com/plantuml/plantuml-server/releases/tag/v1.2022.14)).
- Updated `HorizontalPodAutoscaler` API to use either `autoscaling/v2` or `autoscaling/v2beta2`.

## [v3.16.0] - 2022-11-21

### Changed

- Updated the _PlantUML_ image to [v1.2022.13](https://plantuml.com/changes) ([GH](https://github.com/plantuml/plantuml-server/releases/tag/v1.2022.13)).

## [v3.15.0] - 2022-11-07

### Changed

- Updated the _PlantUML_ image to [v1.2022.12](https://plantuml.com/changes) ([GH](https://github.com/plantuml/plantuml-server/releases/tag/v1.2022.12)).

## [v3.14.0] - 2022-08-26

### Changed

- Updated _PlantUML_ image to [v1.2022.7](https://plantuml.com/changes).

## [v3.13.0] - 2022-06-22

### Added

- Added explicit namespace declaration in templates.
- Added `imagePullSecrets` to replace the deprecated `image.pullSecrets`.
- Added `serviceAccount.automountToken` to default token binding to `false`.

### Changed

- Updated _PlantUML_ image to [v1.2022.6](https://plantuml.com/changes).

### Deprecated

- Deprecated `image.pullSecrets` in favour of `imagePullSecrets`.

## [v3.12.0] - 2022-05-26

### Changed

- Updated _PlantUML_ image to [v1.2022.5](https://plantuml.com/changes).

## [v3.11.0] - 2022-04-11

### Changed

- Updated _PlantUML_ image to [v1.2022.4](https://plantuml.com/changes).

## [v3.10.0] - 2022-03-31

### Added

- Added `commonLabels` to allow the addition of labels to all resources.

### Changed

- Updated _PlantUML_ image to [v1.2022.3](https://plantuml.com/changes).

## [v3.9.0] - 2022-03-16

### Added

- Added the ability to pass in extra arguments to the PlantUML process via the `args` value.

## [v3.8.0] - 2022-03-08

### Changed

- Updated _PlantUML_ image to [v1.2022.2](https://plantuml.com/changes).

## [v3.7.0] - 2022-01-13

### Changed

- Updated _PlantUML_ image to [v1.2022.0](https://plantuml.com/changes).

## [v3.6.0] - 2021-12-27

### Changed

- Updated _PlantUML_ image to [v1.2021.17](https://plantuml.com/changes).

## [v3.5.0] - 2021-12-11

### Changed

- Updated _PlantUML_ image to [v1.2021.16](https://plantuml.com/changes).

## [v3.4.0] - 2021-12-01

### Changed

- Updated _PlantUML_ image to [v1.2021.15](https://plantuml.com/changes).

## [v3.3.0] - 2021-11-15

### Changed

- Updated _PlantUML_ image to [v1.2021.14](https://plantuml.com/changes).

## [v3.2.0] - 2021-10-06

### Changed

- Updated _PlantUML_ image to [v1.2021.12](https://plantuml.com/changes).

## [v3.1.0] - 2021-09-17

### Changed

- Updated _PlantUML_ image to [v1.2021.10](https://plantuml.com/changes).

## [v3.0.0] - 2021-06-17

### Changed

- Support K8s v1.18 ingress changes

### Removed

- Customisable ingress paths per-host as using anything except `/` would break the PlantUML service

## [v2.8.0] - 2021-05-25

### Changed

- Upgraded _PlantUML_ image to `v1.2021.7`

## [v2.7.0] - 2021-05-17

### Changed

- Upgraded _PlantUML_ image to `v1.2021.6`

## [v2.6.0] - 2021-04-26

### Changed

- Upgraded _PlantUML_ image to _v1.2021.5_

## [v2.5.0] - 2021-04-06

### Changed

- Upgraded _PlantUML_ image to _v1.2021.4_
- Support `podLabels` configuration value

## [v2.4.0] - 2021-03-23

### Changed

- Upgraded _PlantUML_ image to _v1.2021.3_

## [v2.3.0] - 2021-03-07

### Changed

- Upgraded _PlantUML_ image to _v1.2021.2_

## [v2.2.1] - 2021-02-05

### Changed

- Fix PDB creation logic

## [v2.2.0] - 2021-02-02

### Changed

- Upgraded _PlantUML_ image to _v1.2021.1_

## [v2.1.1] - 2021-01-15

### Added

- Dynamic probe configuration

## [v2.1.0] - 2021-01-11

### Changed

- Upgraded _PlantUML_ image to _v1.2021.0_

## [v2.0.0] - 2021-01-06

> [!IMPORTANT]
> This release is only compatible with _Helm_ v3.

### Added

- New `priorityClassName` value

### Changed

- Upgraded chart API version to `v2`

## [v1.6.0] - 2021-01-04

### Changed

- Upgraded _PlantUML_ image to _v1.2020.26_

## [v1.5.0] - 2020-12-15

### Changed

- Upgraded _PlantUML_ image to _v1.2020.23_

## [v1.4.0] - 2020-12-02

### Changed

- Upgraded _PlantUML_ image to _v1.2020.21_

## [v1.3.0] - 2020-11-23

### Changed

- Upgraded _PlantUML_ image to _v1.2020.20_

## [v1.2.0] - 2020-10-13

### Changed

- Upgraded _PlantUML_ image to _v1.2020.19_
- Use `.Chart.AppVersion` for default tag value

## [v1.1.2] - 2020-10-09

### Changed

- Fixed cacerts path

## [v1.1.1] - 2020-10-09

### Changed

- Bumping to fix failed CI job.

## [v1.1.0] - 2020-10-09

### Added

- CA certificate support

### Changed

- Empty default ingress hosts
- No memory in default HPA

## [v1.0.0] - 2020-10-07

### Added

- Initial release of [PlantUML](https://github.com/plantuml/plantuml-server) _v1.2020.18_.

<!--
RELEASE LINKS
-->
[UNRELEASED]: https://github.com/stevehipwell/helm-charts/tree/main/charts/plantuml
[v3.50.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.50.0
[v3.49.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.49.0
[v3.48.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.48.0
[v3.47.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.47.0
[v3.46.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.46.0
[v3.45.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.45.0
[v3.44.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.44.0
[v3.43.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.43.0
[v3.42.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.42.0
[v3.41.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.41.0
[v3.40.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.40.0
[v3.39.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.39.0
[v3.38.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.38.0
[v3.37.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.37.0
[v3.36.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.36.0
[v3.35.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.35.0
[v3.34.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.34.0
[v3.33.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.33.0
[v3.32.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.32.0
[v3.31.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.31.0
[v3.30.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.30.0
[v3.29.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.29.0
[v3.28.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.28.0
[v3.27.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.27.0
[v3.26.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.26.0
[v3.25.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.25.0
[v3.24.1]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.24.1
[v3.24.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.24.0
[v3.23.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.23.0
[v3.22.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.22.0
[v3.21.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.21.0
[v3.20.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.20.0
[v3.19.1]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.19.1
[v3.19.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.19.0
[v3.18.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.18.0
[v3.17.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.17.0
[v3.16.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.16.0
[v3.15.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.15.0
[v3.14.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.14.0
[v3.13.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.13.0
[v3.12.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.12.0
[v3.11.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.11.0
[v3.10.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.10.0
[v3.9.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.9.0
[v3.8.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.8.0
[v3.7.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.7.0
[v3.6.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.6.0
[v3.5.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.5.0
[v3.4.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.4.0
[v3.3.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.3.0
[v3.2.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.2.0
[v3.1.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.1.0
[v3.0.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-3.0.0
[v2.8.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.8.0
[v2.7.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.7.0
[v2.6.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.6.0
[v2.5.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.5.0
[v2.4.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.4.0
[v2.3.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.3.0
[v2.2.1]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.2.1
[v2.2.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.2.0
[v2.1.1]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.1.1
[v2.1.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.1.0
[v2.0.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-2.0.0
[v1.6.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-1.6.0
[v1.5.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-1.5.0
[v1.4.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-1.4.0
[v1.3.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-1.3.0
[v1.2.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-1.2.0
[v1.1.2]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-1.1.2
[v1.1.1]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-1.1.1
[v1.1.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-1.1.0
[v1.0.0]: https://github.com/stevehipwell/helm-charts/releases/tag/plantuml-1.0.0
