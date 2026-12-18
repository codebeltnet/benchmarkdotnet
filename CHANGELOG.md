# Changelog

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For more details, please refer to `PackageReleaseNotes.txt` on a per assembly basis in the `.nuget` folder.

## [2.0.1] - 2026-12-18

This is a patch release that leaves the source code under `src/` unchanged, so the public API of both packages is unchanged, but it moves the Console package's runtime dependency `Codebelt.Bootstrapper.Console` to a new major version, 6.0.0. It also adds DocFX run actions, replaces the CI pipeline with separate workflows, and upgrades package dependencies.

### Added

- Added DocFX run actions that link API examples on type pages to generated native and Docker PowerShell scripts, with a build script, a test helper and template support for the run-action client,
- Added GitHub Actions workflows for pull request verification, prereleases, releases, deployments and post-release assurance, along with the DocFX completion script and its test.

### Changed

- Updated `Cuemon.Core` from 11.0.0 to 11.0.1 in the core package and `Codebelt.Bootstrapper.Console` from 5.2.3 to 6.0.0 in the Console package,
- Updated `Codebelt.Extensions.Xunit.App` from 13.0.0 to 13.0.1, `Codebelt.Coverlet.MTP` from 11.0.0 to 11.1.0, `Microsoft.NET.Test.Sdk` from 18.12.0 to 18.13.0, `xunit.v3` and `xunit.v3.runner.console` from 4.0.3 to 4.0.4, `xunit.runner.visualstudio` from 4.0.1 to 4.0.2, and `SonarAnalyzer.CSharp` from 10.36.0.15337 to 10.38.0.16364,
- Updated `.docfx/docfx.json` to use an unversioned xref map, stop setting the `TargetFramework` metadata property, and include the `templates/modern` template,
- Updated the DocFX image build to use the shared `codebeltnet/docfx` builder image, pinned by image ID, and to sign metadata only when the strong-name key is present,
- Updated the examples and run-action links on the `BenchmarkWorkspace`, `BenchmarkWorkspaceOptions`, `BenchmarkWorkspaceOptionsExtensions`, `BenchmarkContext`, `BenchmarkProgram` and `ServiceCollectionExtensions` type pages,
- Updated the service-update workflow and `bump-nuget.py` so service updates accept canonical `source-repo` and `source-version` keys with legacy fallback and run only from `main`,
- Updated the scorecard workflow to drop its read-all token permissions and move its actions to current major version tags,
- Updated downstream dispatch to wait for release assurance and to send both canonical and legacy payload keys,
- Updated `.github/CONTRIBUTING.md` with the workflow layout and the release and deployment handoffs,
- Updated the README CI badge to the PR flow workflow and added a Greptile badge,
- Updated `.gitignore` to ignore generated `.docfx/run-actions/` output,
- Updated `AGENTS.md` with DocFX run-action rules and the restriction that include directives appear only on namespace pages.

### Removed

- Removed `.github/workflows/ci-pipeline.yml`, which the new verification, pull request and release workflows replace,
- Removed `.docfx/Dockerfile.docfx` and `.docfx/nginx.conf`, which the DocFX image no longer uses.

## [2.0.0] - 2026-11-12

This major release adds .NET 11 support and removes the .NET 9 target from both packages. It also updates benchmark tooling, dependencies, CI, and documentation hosting.

### Added

- .NET 11 package and test targets for `Codebelt.Extensions.BenchmarkDotNet` and `Codebelt.Extensions.BenchmarkDotNet.Console`,
- `SonarAnalyzer.CSharp` 10.36.0.15337 for source projects.

### Changed

- Updated `Codebelt.Coverlet.MTP` from 10.1.0 to 11.0.0, `Codebelt.Extensions.Xunit.App` from 12.0.2 to 13.0.0, `Codebelt.Bootstrapper.Console` from 5.2.2 to 5.2.3, and `Cuemon.Core` from 10.8.1 to 11.0.0,
- Updated `Microsoft.NET.Test.Sdk` from 18.11.0 to 18.12.0, `Microsoft.Testing.Extensions.HangDump` from 2.5.1 to 2.5.3, and `xunit.v3` and `xunit.v3.runner.console` from 4.0.2 to 4.0.3,
- Updated the benchmark runner and examples to use .NET 10 and .NET 11, and enforced file-scoped namespaces in the repository's C# style configuration,
- Moved Linux CI jobs and the WSL test environment to Ubuntu 26.04, and split Docker test environments by .NET 10 and .NET 11,
- Updated the Scorecard action pins and schedule and removed its branch-protection-rule trigger,
- Updated service-update version selection to use Git tags and preserve newer pending release drafts,
- Changed documentation asset caching so successful fingerprinted assets and revalidations can be cached while errors are not cached, and disabled range requests for those assets.

### Removed

- The .NET 9 targets from both packages, their tests, and benchmark projects; the packages now target .NET 10 and .NET 11,
- The repository's benchmark prompt.

## [1.3.5] - 2026-10-17

This is a patch release that updates dependencies, consolidates agent guidance and revises documentation hosting.

### Added

- Added `nginx.conf` for port 8080, immutable caching of fingerprinted public assets and disabled caching and validators for stable documentation URLs.

### Changed

- Updated `Cuemon.Core` from 10.7.1 to 10.8.1,
- Updated `Codebelt.Extensions.Xunit.App` from 12.0.1 to 12.0.2,
- Updated `Microsoft.NET.Test.Sdk` from 18.10.0 to 18.11.0,
- Replaced `Microsoft.Testing.Extensions.CodeCoverage` with `Codebelt.Coverlet.MTP` 10.1.0 and added `Microsoft.Testing.Extensions.HangDump` 2.5.1,
- Updated `xunit.runner.visualstudio` from 4.0.0 to 4.0.1,
- Updated `xunit.v3`, `xunit.v3.runner.console` from 4.0.0 to 4.0.2,
- Updated `Codebelt.Bootstrapper.Console` from 5.2.1 to 5.2.2,
- Consolidated the complete test, benchmark and XML documentation guidance in `AGENTS.md`, preserving examples and path scopes and updating guidance links,
- Configured DocFX for separate member pages, the `templates/ms-style` template and a monthly sitemap; switched documentation containers to `dhi.io/nginx` and the `codebeltnet/docfx:2` builder.

## [1.3.4] - 2026-09-12

This is a patch release focused on dependency upgrades, code coverage infrastructure modernization, and developer experience improvements through enhanced tooling and documentation.

### Added

- `.editorconfig` file to enforce code formatting standards and analyzer severity rules across the repository,
- `.gitattributes` file to configure Git line ending behavior and merge strategy for consistent checkout across platforms,
- `global.json` to pin .NET SDK version and configure Microsoft.Testing.Platform as the test runner,
- Comprehensive developer documentation in `.github/CONTRIBUTING.md` with detailed local development setup, build commands, test procedures, and package workflow.

### Changed

- Replaced coverlet code coverage tooling with Microsoft.Testing.Extensions.CodeCoverage for improved integration with xUnit v3 and Microsoft Testing Platform,
- Upgraded Codebelt.Bootstrapper.Console from 5.2.0 to 5.2.1,
- Upgraded Codebelt.Extensions.Xunit.App from 11.2.1 to 12.0.1,
- Upgraded Cuemon.Core from 10.7.0 to 10.7.1,
- Upgraded Microsoft.NET.Test.Sdk from 18.9.0 to 18.10.0,
- Upgraded MinVer from 7.0.0 to 8.0.0,
- Upgraded xUnit v3 from 3.2.2 to 4.0.0 (including xunit.v3.runner.console and xunit.runner.visualstudio),
- Restructured `.github/CONTRIBUTING.md` with step-by-step development instructions, testing procedures, and package documentation workflow.

## [1.3.3] - 2026-08-15

This is a patch release focused on dependency upgrades and test infrastructure consolidation to improve compatibility and reduce maintenance overhead.

### Changed

- Upgraded Microsoft.NET.Test.Sdk from 18.8.1 to 18.9.0,
- Upgraded Codebelt.Bootstrapper.Console from 5.1.2 to 5.2.0,
- Upgraded Codebelt.Extensions.Xunit.App from 11.1.2 to 11.2.1,
- Upgraded Cuemon.Core from 10.5.5 to 10.7.0,
- Consolidated test environment Docker images into a unified multi-version runner image (8-9-10-11) to streamline test configuration and reduce setup complexity.

## [1.3.2] - 2026-07-22

This is a patch release focused on dependency updates, build configuration corrections, and infrastructure refinements.

### Changed

- Upgraded `Codebelt.Bootstrapper.Console` from 5.1.1 to 5.1.2,
- Upgraded `Codebelt.Extensions.Xunit.App` from 11.1.1 to 11.1.2,
- Upgraded `Cuemon.Core` from 10.5.4 to 10.5.5,
- Upgraded `Microsoft.NET.Test.Sdk` from 18.7.0 to 18.8.1,
- Updated nginx base image in DocFX dockerfile from 1.31.2-alpine to 1.31-alpine for stability tracking,
- Consolidated DocFX documentation guidance in AGENTS.md under the dotnet-docfx-digest block.

### Fixed

- Corrected MSBuild property name from `AnalysisLevel` to `AnalysisMode` in benchmark and test project configurations to properly control code analysis behavior.

## [1.3.1] - 2026-06-29

This is a patch release focused on documentation infrastructure improvements, CI/CD pipeline hardening, and keeping dependencies current.

### Added

- Type-level DocFX documentation files (`.docfx/api/types/`) for all public types including `BenchmarkWorkspace`, `BenchmarkWorkspaceOptions`, `BenchmarkWorkspaceOptionsExtensions`, `BenchmarkContext`, `BenchmarkProgram`, and `ServiceCollectionExtensions`, with copy/paste-ready usage examples for each type,
- Comprehensive DocFX documentation maintenance guidelines in AGENTS.md covering documentation standards, public API documentation requirements, compilation validation, availability documentation, and documentation artifact management.

### Changed

- DocFX configuration updated to properly segregate and manage namespace-level and type-level overwrite files, preventing documentation duplication and improving build clarity,
- CI/CD deployment condition improved to use explicit job result checking with `always()` to ensure that skipped optional jobs (such as disabled macOS matrix runs) do not suppress deployment,
- Upgraded `Microsoft.NET.Test.Sdk` from 18.6.0 to 18.7.0,
- Updated Dockerfile configuration for DocFX builds.

## [1.3.0] - 2026-06-05

This is a minor release focused on code organization improvements, test coverage expansion, CI/CD pipeline hardening, and comprehensive agent guidance. The release refactors target framework parsing logic for better testability, expands the test suite for core workspace classes, extends CI/CD support to macOS environments, and establishes clear conventions and standards for AI agent collaboration in the repository.

### Added

- Comprehensive agent guidance document (AGENTS.md) for AI agents working in the repository, covering project overview, coding standards, project structure, test conventions, and CI/CD practices,
- Local-only `.bot/` folder for agent ideation, product requirement documents, design proposals, and agentic loop state,
- Code coverage standards to agent guidance establishing that `ExcludeFromCodeCoverage` attribute must not be used; unmeasurable code paths should be refactored or removed,
- macOS test matrix to CI/CD pipeline with conditional execution for platform-specific testing,
- Extracted `ParseTargetFrameworkMoniker` method in `BenchmarkWorkspaceOptions` class for improved code organization and testability,
- Expanded test coverage for `BenchmarkWorkspaceOptions`, `BenchmarkProgram`, and `ServiceCollectionExtensions` classes.

### Changed

- `BenchmarkProgram` class in the Codebelt.Extensions.BenchmarkDotNet.Console namespace was significantly enhanced with comprehensive async support including `RunAsync()` method overloads (both generic and non-generic variants) for asynchronous benchmark execution,
- Refactored target framework moniker parsing logic in `BenchmarkWorkspaceOptions` for better separation of concerns and improved testability,
- Upgraded `Microsoft.NET.Test.Sdk` from 18.5.1 to 18.6.0,
- Improved CI/CD pipeline configuration with more robust conditional execution logic,
- Updated documentation API references in Console namespace.

## [1.2.7] - 2026-05-22

This is a service update that focuses on package dependencies.

## [1.2.6] - 2026-04-17

This is a service update that focuses on package dependencies.

## [1.2.5] - 2026-03-23

This is a patch release focused on keeping package dependencies current, improving documentation branding, and hardening the build and test infrastructure.

### Added

- Added `Docker-Ubuntu (net10)` test environment for explicit .NET 10 testing,
- Added Carter package mapper to automated NuGet version-bump detection in CI.

### Changed

- Upgraded `Codebelt.Bootstrapper.Console` from 5.0.4 to 5.0.5,
- Upgraded `Codebelt.Extensions.Xunit.App` from 11.0.7 to 11.0.8,
- Upgraded `Cuemon.Core` from 10.4.0 to 10.5.0,
- Upgraded `coverlet.collector` and `coverlet.msbuild` to 8.0.1,
- Renamed `Docker-Ubuntu` test environment to `Docker-Ubuntu (net9)` for clarity,
- Simplified MSBuild task for reading package release notes from file-based approach to direct `System.IO.File::ReadAllText`,
- Updated DocFX API documentation homepage title from "Bootstrapper API" to "BenchmarkDotNet API",
- Fixed formatting in GitHub Actions service-update workflow for release notes entry generation.

## [1.2.4] - 2026-02-28

This is a service update that focuses on package dependencies.

## [1.2.3] - 2026-02-20

This is a service update that focuses on package dependencies.

## [1.2.2] - 2026-02-15

This is a service update that focuses on package dependencies.

## [1.2.1] - 2026-01-20

This is a service update that focuses on package dependencies.

## [1.2.0] - 2025-12-19

Technically, this is a major release due to the removal of BenchmarkWorker class in the Codebelt.Extensions.BenchmarkDotNet.Console namespace. However, since this library is new and the external API remains unchanged, we have decided to label this release as a minor update.

### Removed

- `BenchmarkWorker` class in the Codebelt.Extensions.BenchmarkDotNet.Console namespace has been removed. Its functionality has been merged into the `BenchmarkProgram` class to streamline the hosting and execution of benchmarks.

## [1.1.0] - 2025-12-14

This release introduces several enhancements and fixes to improve the functionality and usability of the `Codebelt.Extensions.BenchmarkDotNet` and `Codebelt.Extensions.BenchmarkDotNet.Console` packages.

### Changed

- `BenchmarkWorkspace` class in the Codebelt.Extensions.BenchmarkDotNet namespace was extended with two new static methods; `GetReportsResultsPath` and `GetReportsTuningPath` for retrieving the paths to the reports results and tuning directories respectively,
- `BenchmarkWorkspaceOptions` class in the Codebelt.Extensions.BenchmarkDotNet namespace was extended with an additional new property; `SkipBenchmarksWithReports` that indicates whether benchmarks that already have generated reports should be skipped during execution,
- `BenchmarkProgram` class in the Codebelt.Extensions.BenchmarkDotNet.Console namespace was extended to support an optional service configurator delegate for customizing the `IServiceCollection` during host building,
- `BenchmarkWorker` class in the Codebelt.Extensions.BenchmarkDotNet.Console namespace was extended to support skipping benchmarks that already have generated reports based on the `BenchmarkWorkspaceOptions.SkipBenchmarksWithReports` property,
- `BenchmarkWorker` class in the Codebelt.Extensions.BenchmarkDotNet.Console namespace was changed to conditionally suppress console status messages in services based on whether you are in a debugging session or not.

### Fixed

- `BenchmarkWorkspaceOptions` class in the Codebelt.Extensions.BenchmarkDotNet namespace was fixed so it no longer relies on Danish culture.

## [1.0.0] - 2025-12-12

This is the initial stable release of the `Codebelt.Extensions.BenchmarkDotNet` and `Codebelt.Extensions.BenchmarkDotNet.Console` packages.

### Added

- ADDED `BenchmarkWorkspace` class in the Codebelt.Extensions.BenchmarkDotNet namespace that provides a default implementation of `IBenchmarkWorkspace` for discovering and handling assemblies and their generated artifacts in BenchmarkDotNet,
- ADDED `BenchmarkWorkspaceOptions` class in the Codebelt.Extensions.BenchmarkDotNet namespace that specifies configuration options that is related to the `BenchmarkWorkspace` class,
- ADDED `BenchmarkWorkspaceOptionsExtensions` class in the Codebelt.Extensions.BenchmarkDotNet namespace that consist of extension methods for the `BenchmarkWorkspaceOptions` class: `ConfigureBenchmarkDotNet`,
- ADDED `IBenchmarkWorkspace` interface in the Codebelt.Extensions.BenchmarkDotNet namespace that defines a way for discovering and handling assemblies and their generated artifacts in BenchmarkDotNet,
- ADDED `ServiceCollectionExtensions` class in the Codebelt.Extensions.BenchmarkDotNet namespace that consist of extension methods for the IServiceCollection interface: `AddBenchmarkWorkspace` and `AddBenchmarkWorkspace{TWorkspace}`,
- ADDED `BenchmarkContext` class in the Codebelt.Extensions.BenchmarkDotNet.Console namespace that represents the command-line context for a benchmark run,
- ADDED `BenchmarkProgram` class in the Codebelt.Extensions.BenchmarkDotNet.Console namespace that provides the main entry point for hosting and running benchmarks using BenchmarkDotNet,
- ADDED `BenchmarkWorker` class in the Codebelt.Extensions.BenchmarkDotNet.Console namespace that is responsible for executing benchmarks within the console host.

[2.0.1]: https://github.com/codebeltnet/benchmarkdotnet/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.3.5...v2.0.0
[1.3.5]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.2.7...v1.3.0
[1.2.7]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.2.6...v1.2.7
[1.2.6]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.2.5...v1.2.6
[1.2.5]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.2.4...v1.2.5
[1.2.4]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.2.3...v1.2.4
[1.2.3]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.2.2...v1.2.3
[1.2.2]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/codebeltnet/benchmarkdotnet/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/codebeltnet/benchmarkdotnet/releases/tag/v1.0.0
