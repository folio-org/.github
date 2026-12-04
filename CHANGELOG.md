# Change history for .github

## IN PROGRESS

* (Add more progress summary items above here.)

## [1.17.7](https://github.com/folio-org/.github/tree/v1.17.7) (2026-12-04)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.17.6...v1.17.7)

* FOLIO-4509 Allow yaz as an apt dependency in Maven workflows - in #182

## [1.17.6](https://github.com/folio-org/.github/tree/v1.17.6) (2026-10-28)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.17.5...v1.17.6)

* Update golangci-lint version to v2.15 - in #179
* FOLIO-4582 Upgrade go-lint staticcheck from 2026.1 to 2026.2.2 - in #180

## [1.17.5](https://github.com/folio-org/.github/tree/v1.17.5) (2026-10-12)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.17.4...v1.17.5)

* Gradle: Set the ModuleDescriptor identifier and Docker image from the artifact version - in #177

## [1.17.4](https://github.com/folio-org/.github/tree/v1.17.4) (2026-09-23)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.17.3...v1.17.4)

* Skip integration tests during Maven deploy - in #175

## [1.17.3](https://github.com/folio-org/.github/tree/v1.17.3) (2026-09-22)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.17.2...v1.17.3)

* FOLIO-4572: Add optional `coverage-path` input for Go modules whose sources are not in `src` - in #173

## [1.17.2](https://github.com/folio-org/.github/tree/v1.17.2) (2026-09-15)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.17.1...v1.17.2)

* FOLIO-4569: Use npm-folio to install UI deps on release branches - in #170
* FOLIO-4554: add write permissions to dependency submission - in #171

## [1.17.1](https://github.com/folio-org/.github/tree/v1.17.1) (2026-08-27)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.17.0...v1.17.1)

* FOLIO-4382: golangci-lint 2.13 fixing go 1.27.0 math/rand/v2 issue - in #168

## [1.17.0](https://github.com/folio-org/.github/tree/v1.17.0) (2026-08-12)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.16.3...v1.17.0)

* FOLIO-4555 Double-quote variables - in #164, #166
* FOLIO-4554 Create Reusable workflows for Gradle based modules - in #165

## [1.16.3](https://github.com/folio-org/.github/tree/v1.16.3) (2026-07-14)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.16.2...v1.16.3)

* FOLIO-4547 Enable configure docker-enable-other-artifacts improve ls target - in #162

## [1.16.2](https://github.com/folio-org/.github/tree/v1.16.2) (2026-07-13)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.16.1...v1.16.2)

* FOLIO-4544 Add switch for turning off UI module publish step - in #159
* FOLIO-4547 Enable configure docker-enable-other-artifacts - in #160

## [1.16.1](https://github.com/folio-org/.github/tree/v1.16.1) (2026-05-21)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.16.0...v1.16.1)

* FOLIO-4126 Enable java-version=25 for upcoming Umbrellaleaf - in #158

## [1.16.0](https://github.com/folio-org/.github/tree/v1.16.0) (2026-05-20)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.15.3...v1.16.0)

FOLIO-4509 Enable maven install apt dependencies from restricted list - in #154
FOLIO-4382 Upgrade golangci-lint from 2.11 to 2.12 - in #155
FOLIO-4518 Use opzkit/godeadcode-action at go-lint-deadcode.yml - in #156

## [1.15.3](https://github.com/folio-org/.github/tree/v1.15.3) (2026-05-18)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.15.2...v1.15.3)

* FOLIO-4382 Upgrade various Actions for UI and Go Workflows
* FOLIO-4515 Use 0-9 rather than \d for bash regex docker Workflow - in #152

## [1.15.2](https://github.com/folio-org/.github/tree/v1.15.2) (2026-05-06)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.15.1...v1.15.2)

* FOLIO-3202 api-lint: Improve yarn install - in #146
* FOLIO-4382 Upgrade various Actions for Go Workflows - in #147
* FOLIO-4382 Upgrade various Actions for UI Workflows - in #148
* FOLIO-4506 Fail release builds when lockfiles pin snapshot dependencies - in #149

## [1.15.1](https://github.com/folio-org/.github/tree/v1.15.1) (2026-04-22)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.15.0...v1.15.1)

* FOLIO-4489 Use env vars for go workflows
* FOLIO-4501: Bump golangci-lint 2.6 -> 2.11, avoid go-golangci-lint-args.sh - in #140
* FOLIO-4502: Bump staticcheck 2025.1 to 2026.1 in go-lint-staticcheck.yml - in #141
* FOLIO-4503: Merge duplicate code: docker-/go-version-number.yml - in #144

## [1.15.0](https://github.com/folio-org/.github/tree/v1.15.0) (2026-04-18)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.14.4...v1.15.0)

* FOLIO-4498: Retry when ModuleDescriptor registry times out - in #136
* FOLIO-4423 Wait until Okapi is actually ready for dependency check - in #137

## [1.14.4](https://github.com/folio-org/.github/tree/v1.14.4) (2026-04-14)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.14.3...v1.14.4)

* FOLIO-4489 Use env vars for docker workflows

## [1.14.3](https://github.com/folio-org/.github/tree/v1.14.3) (2026-04-06)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.14.2...v1.14.3)

* Use custom Maven settings.xml in the maven-build workflow to specify dependency search order

## [1.14.2](https://github.com/folio-org/.github/tree/v1.14.2) (2026-04-01)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.14.1...v1.14.2)

* FOLIO-4382 Upgrade actions/setup-node from v4 to v6 - in #126
* Use `_authToken` NPM Bearer Token for NPM registry auth
* Use `NPM_TOKEN_2` GA secret

## [1.14.1](https://github.com/folio-org/.github/tree/v1.14.1) (2026-03-20)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.14.0...v1.14.1)

* FOLIO-4382 Upgrade various Actions for Maven and Docker Workflows in #125

## [1.14.0](https://github.com/folio-org/.github/tree/v1.14.0) (2026-03-18)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.13.4...v1.14.0)

* Doc: Update README-maven.md - in #122
* FOLIO-4132 Doc: Do re-run failed job Publish ModuleDescriptor - in #123
* FOLIO-4469 bump node from v20.x to v22.x - in #124

## [1.13.4](https://github.com/folio-org/.github/tree/v1.13.4) (2026-03-10)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.13.3...v1.13.4)

* FOLIO-4472 Increase timeout for all ModuleDescriptor publish - in #121

## [1.13.3](https://github.com/folio-org/.github/tree/v1.13.3) (2026-02-12)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.13.2...v1.13.3)

* FOLIO-4109 Improve release-procedures doc patch release - in #114
* FOLIO-4454 Document Maven release procedures - in #115
* FOLIO-4462 Disable UI test result comments on PRs for dependabot branches - in #117

## [1.13.2](https://github.com/folio-org/.github/tree/v1.13.2) (2026-01-29)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.13.1...v1.13.2)

* Add actionlint CI task - in #107
* FOLIO-4424 Emphasise docker-health-command failure or missing - in #111
* FOLIO-4132 Document more for branch protection checks - in #112
* FOLIO-4126 Workflows for Maven-based repos Phase 5 - in #113

## [1.13.1](https://github.com/folio-org/.github/tree/v1.13.1) (2026-01-27)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.13.0...v1.13.1)

* FOLIO-4126 Workflows for Maven-based repos Phase 4 - in #110

## [1.13.0](https://github.com/folio-org/.github/tree/v1.13.0) (2026-01-27)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.12.0...v1.13.0)

* FOLIO-4126 Add monorepo support to Maven actions - in #106
* FOLIO-4427 Ensure build success before deploy-maven-artifacts, docker-publish - in #108
* FOLIO-4126 Workflows for Maven-based repos Phase 3 - in #109

## [1.12.0](https://github.com/folio-org/.github/tree/v1.12.0) (2026-01-26)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.11.1...v1.12.0)

* FOLIO-4126 Workflows for Maven-based repos Phase 2 - in #105

## [1.11.1](https://github.com/folio-org/.github/tree/v1.11.1) (2026-01-21)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.11.0...v1.11.1)

* FOLIO-4126 Always update snapshots when building - in #102

## [1.11.0](https://github.com/folio-org/.github/tree/v1.11.0) (2026-01-19)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.10.1...v1.11.0)

* FOLIO-4109 Highlight additional step patch release - in #84
* FOLIO-3944 Upgrade Actions for workflow-templates API Workflows - in #85
* FOLIO-4382 Upgrade go-lint-golangci, enable go1.25 - in #86
* FOLIO-4382 Use actions/checkout v6 - in #87
* FOLIO-4382 Upgrade actions for docker-description - in #88
* FOLIO-4382 Upgrade actions for go - in #89
* Advise to use actionlint while developing - in #90
* FOLIO-4382 Upgrade various Actions for UI Workflows - in #91
* FOLIO-4126 Workflows for Maven-based repos Phase 1 - in #92

## [1.10.1](https://github.com/folio-org/.github/tree/v1.10.1) (2025-10-04)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.10.0...v1.10.1)

* FOLIO-4377 Update ui-sonarcloud.yml - in #82
* FOLIO-4377 use sonarsource/sonarqube-scan-action v6 for go-sonarcloud - in #83

## [1.10.0](https://github.com/folio-org/.github/tree/v1.10.0) (2025-10-02)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.9.1...v1.10.0)

* FOLIO-4287 Bump golangci-lint-action to 8, golangci-lint to v2 - in #81
* FOLIO-4287 Restore golangci_args config

## [1.9.1](https://github.com/folio-org/.github/tree/v1.9.1) (2025-02-25)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.9.0...v1.9.1)

* Add CHANGELOG, reference Being John Malkovich.
* FOLIO-4240 Disable okapi dependency check if `publish-module-descriptor` is `false` (UI workflow)

## [1.9.0](https://github.com/folio-org/.github/tree/v1.9.0) (2025-02-18)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.8.0...v1.9.0)

* FOLIO-4190 - migrate to sonarcube-scan-action in #77

## [1.8.0](https://github.com/folio-org/.github/tree/v1.8.0) (2025-02-13)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.7.0...v1.8.0)

* FOLIO-3994 go-lint: Upgrade golangci-lint to v1.63 - by @dcrossleyau in #69
* FOLIO-4126 FOLIO-4136 Commence top-level maven Workflow - by @dcrossleyau in #70
* FOLIO-4126 Emphasise maven Workflows are in-development - by @dcrossleyau in #71
* FOLIO-3994 Use sonarqube-scan-action - by @dcrossleyau in #72
* FOLIO-4039 Use consistent variable name publish-module-descriptor - by @dcrossleyau in #73
* FOLIO-3203 api-doc: trigger on ModuleDescriptor changes - by @dcrossleyau in #74
* FOLIO-3994 go-lint: Use specific patch version golangci-lint - by @dcrossleyau in #75
* FOLIO-3994 go-lint: Use staticcheck 2025.1 - by @dcrossleyau in #76

## [1.7.0](https://github.com/folio-org/.github/tree/v1.7.0) (2024-11-26)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.6.0...v1.7.0)

* FOLIO-3994 FOLIO-4083 Improve READMEs Go - by @dcrossleyau in #59
* FOLIO-4109 Document the release procedure - by @dcrossleyau in #60
* FOLIO-4126 Remove partially implemented Maven workflow templates - by @dcrossleyau in #63
* STRIPES-951 Delete NPM workflow templates - by @julianladisch in #64
* Fix UI workflow documentation typo - by @ncovercash in #65
* FOLIO-3994 go-lint: Upgrade golangci-lint to v1.62 - by @dcrossleyau in #66
* FOLIO-4039 Force fetch git tags - by @dcrossleyau in #68

## [1.6.0](https://github.com/folio-org/.github/tree/v1.6.0) (2024-10-28)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.5.0...v1.6.0)

* [FOLIO-4039] Update example at README-docker - by @dcrossleyau in #54
* [FOLIO-4086] Fix shared UI GitHub Actions workflow not running for tags - by @ncovercash in #55
* [FOLIO-3994 FOLIO-4083] Initial go-lint centralised Workflows - by @dcrossleyau in #56
* [FOLIO-3994 FOLIO-4083] Improve README-go-lint - by @dcrossleyau in #57
* [FOLIO-3994 FOLIO-4083] Improve README-go-lint - by @dcrossleyau in #58

## [1.5.0](https://github.com/folio-org/.github/tree/v1.5.0) (2024-09-25)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.4.1...v1.5.0)

* [FOLIO-3994] Go Workflows explain SonarCloud configuration by @dcrossleyau in #51
* [FOLIO-3994] Document Sonar FOLIO Go way by @dcrossleyau in #52
* [FOLIO-4077] Freeze lockfile when running yarn install by @ncovercash in #53

## [1.4.1](https://github.com/folio-org/.github/tree/v1.4.1) (2024-09-20)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.4.0...v1.4.1)

* [FOLIO-4076] Fix missing parameter in UI workflow by @ncovercash in #50

## [1.4.0](https://github.com/folio-org/.github/tree/v1.4.0) (2024-09-20)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.3.0...v1.4.0)

* [FOLIO-3994] Initial Go SonarCloud by @dcrossleyau in #48
* [FOLIO-4076] Support custom GA yarn.lock retention by @ncovercash in #49

## [1.3.0](https://github.com/folio-org/.github/tree/v1.3.0) (2024-09-18)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.2.2...v1.3.0)

* FOLIO-3994 FOLIO-4039 Enable docker tag version always by @dcrossleyau in #44
* FOLIO-3994 Go update launchDescriptor which registry by @dcrossleyau in #45
* FOLIO-3994 Improve doc Go Workflows by @dcrossleyau in #46
* FOLIO-4070 Make sonarcloud CI task optional by @ncovercash in #47

## [1.2.2](https://github.com/folio-org/.github/tree/v1.2.2) (2024-09-12)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.2.1...v1.2.2)

* Only download sonar coverage reports for enabled test suites by @ncovercash in #43

## [1.2.1](https://github.com/folio-org/.github/tree/v1.2.1) (2024-09-05)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.2.0...v1.2.1)

* FOLIO-4039 Initial docker workflows by @dcrossleyau in #38
* Use new CI number calculation by @ncovercash in #39

## [1.2.0](https://github.com/folio-org/.github/tree/v1.2.0) (2024-08-28)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.1.0...v1.2.0)

* Require module descriptor generation (generate-module-descriptor) for publishing (publish-module-descriptor)
* All dependency installation before publish (install-before-publish)

## [1.1.0](https://github.com/folio-org/.github/tree/v1.1.0) (2024-05-22)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.0.1...v1.1.0)

* bump node-version from v18.x to v20.x. Refs FOLIO-4007.

## [1.0.1](https://github.com/folio-org/.github/tree/v1.0.1) (2024-05-03)
[Full Changelog](https://github.com/folio-org/.github/compare/v1.0.0...v1.0.1)

* Fixes error where tags would not deploy when not on a master/main branch

## [1.0.0](https://github.com/folio-org/.github/tree/v1.0.0) (2024-04-22)

* Initial reusable UI workflow
