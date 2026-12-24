# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- Updated `serde_json` to address three RustSec advisories and replaced yanked
  `serde` dependencies to restore dependency checks.
- Updated the vulnerable `url` and yanked `pin-project-lite` dependencies and
  removed an obsolete `chrono` advisory exception to restore dependency checks.
- Fixed documentation directory links to require index pages and valid heading
  fragments while preserving repository directory links.
- Fixed release preparation to reject changed assets, missing checksums, invalid
  package inventories, and incorrect version or signed build identities.
- Made MCP HTTP readiness integration coverage resilient to slower CI runners.
- Fixed release-test process cleanup on Linux and stopped server children after
  launcher exit on Unix and Windows.
- Fixed test isolation for mixed-case Windows environment settings and made
  stdio test cleanup wait for the server process after a failure.
- Fixed parameterless MCP tool calls when clients omit the optional arguments field.
- Made MCP move and delete tools preview changes by default.
- Kept diagnostic logs on stderr so they do not mix with CLI or stdio MCP data.
- Fixed CatVer parsing with the `ini` 2.0 dependency.
- Fixed stdio MCP installs so missing ROM arguments fail fast instead of generating
  invalid server commands.
- Fixed the VS Code build tasks to default to `cargo` while retaining Windows-only
  PowerShell wrapper execution.
- Fixed cross-platform CI validation for CLI argument tests.
- Fixed Windows MCP installation through `.cmd` launchers when the launcher path
  contains spaces.
- Fixed the Windows workspace build task by initializing the Visual C++ environment
  required by native Rust dependencies.
- Fixed Windows command-script MCP installation by avoiding duplicate quoting
  when invoking launchers through `cmd.exe`.
- Fixed non-Windows builds after adding Windows MCP client installation support.
- Fixed VS Code MCP installation on Windows when the client launcher is installed
  under a path containing spaces.
- Fixed Windows MCP client installation when a supported CLI is exposed through a
  `.cmd` or `.bat` PATH launcher, including Unicode program names and actionable
  client-specific error messages.
- Removed the unused `indicatif` workspace dependency so Cargo 1.100.0 can
  fetch dependencies when CI treats build warnings as errors.
- Removed the unused direct MCP `tokio-stream` dependency and added the policy
  test fixture's build script so strict Cargo builds and dependency checks pass.
- Made controlled dependency test assertions ignore diagnostic color codes
  while preserving exit-code and message checks.
- Reset the controlled dependency tests' native exit code after successful tests
  and cleanup so GitHub Actions does not report an expected failure as a failed step.

### Changed

- Replaced automatic release publication with verified-tag draft preparation.
  Added read-only PR and manual packaging, checksums, and separate signed
  provenance verification. Publication still needs explicit maintainer approval.
- Activated nine genuine source-named merge checks and future release
  immutability after separate approval and live-setting verification.
- Displayed the supported systems directly in the `mcp install` command help.
- Updated installation and usage documentation for downloadable release binaries.
- Configured MCP servers now use a fixed required ROM folder and shared metadata source settings.
- Added MIT license information to the README.
- Aligned GitHub rulesets with beyond-gate's approved automated-check policy.
  Required docs builds on every pull request and protected version tags.
- Updated Rust dependencies and the docs dependency lockfile. Pinned current
  GitHub Actions releases and the docs pnpm version.
- Replaced CLI `chrono` use with maintained `jiff` while preserving local
  source timestamp text. Added one approved SDK maintenance-advisory exception,
  limited to the current dependency parents and expiring on 2026-12-20.
- Added the docs npm project to the monthly Dependabot policy and its separate
  security-update group.

- Documented the custom MCP HTTP contract, official SDK support limits,
  current specification gaps, and a separate Streamable HTTP migration proposal.
- Removed duplicate CI integration test runs and enforced the committed Cargo
  lockfile for CI lint, test, and build commands on all three platforms.
- Migrated the MCP server to the official Rust `rmcp` SDK while keeping its
  HTTP, WebSocket, and stdio interfaces.
- Upgraded the documentation site to VitePress `2.0.0-alpha.21`.
- Changed CLI data inputs to named options, leaving the ROM folder as the only
  permitted positional argument.
- Aligned GitHub Actions and Cargo Dependabot updates with the shared monthly
  maintenance policy.

### Removed

- Removed temporary duplicate documentation and dependency jobs after verified
  protection activation. The required checks remain unchanged.

### Added

- Added Markdown style and local-link checks and TypeScript CodeQL analysis
  for the documentation project.
- Explicitly included the VitePress configuration directory in TypeScript
  CodeQL analysis.
- Added private vulnerability reporting guidance and a latest-release-only
  security support policy without fixed response or repair commitments.
- Added pinned, shared Rust advisory and license checks with full dependency
  graph coverage, controlled failure tests, and explicit offline freshness limits.

- Added populated official SDK HTTP regression coverage and an explicit
  reproducer for unsupported modern MCP discovery, without changing server behavior.
- Added release package smoke tests on Linux, macOS, and Windows before
  publication, including fresh archive extraction, bounded startup checks,
  extracted CLI queries, and MCP server calls through the packaged CLI.
- Added deterministic populated CLI and MCP flow tests for exact JSON results,
  safe move/delete execution, collisions, authorization, audits, and metadata
  cache operations.
- Added `ARCADEJANITOR_CACHE_DIR` for an explicit managed cache directory,
  including isolated process tests on Windows.
- Added HTTP and stdio transport selection to `mcp install`, including optional
  automatic startup for locally hosted HTTP MCP servers.
- Added a VitePress documentation website with installation, CLI, MCP server, and development guides.
- Added VS Code Insiders as an `mcp install` target using the `code-insiders` CLI.
- Added contributor guidance, shared VS Code Rust quality settings, and formatting
  and lint tasks.
- Added automated Rust setup steps for GitHub Copilot coding agent sessions.
- Added stdio MCP server support for direct VS Code and Copilot CLI configuration.
- Added `arcadejanitor mcp start` to launch the packaged MCP server for a ROM folder.
- Added `arcadejanitor mcp install` to configure the MCP server for VS Code, GitHub Copilot CLI,
  or Claude Code.
- Added integration coverage for metadata failures, ROM deletion and movement edge cases, and
  CLI error handling.

### Security

- Removed the old MCP dependency chain that used vulnerable `rustls-webpki`.
- Replaced vulnerable documentation dependencies with Vite 8 and patched
  Source Map JS dependencies. The new toolchain no longer uses Esbuild.

## [0.1.0] - 2026-08-30

### Added

- Added weekly Dependabot updates for GitHub Actions and Rust dependencies.
- Added CI, release, Rust toolchain, Rust edition, and license badges to the project README.
- Added the ArcadeJanitor logo to the project README.
- Added `rom stats --show-unmatched` to list uncatalogued ROM archives.
- Added automated standalone Linux, macOS, and Windows release packages for version tags.
- Added this Keep a Changelog 1.1.0-formatted changelog.
- Added simple GitHub issue forms for bug reports, feature requests, and support questions.
- Added a pull request template with summary, testing, and review checklists.
- Added committed 100-entry integration fixtures and end-to-end CLI and MCP HTTP tests.
- Added VS Code tasks for running the CLI and MCP integration test suites together or separately.
- Added automatic extraction and OS cache reuse for MAME XML metadata.
- Added a modern, color-aware CLI help layout with a ArcadeJanitor logo in interactive terminals.
- Improved the Windows MCP build task to initialize the Visual C++ toolchain automatically.
- Added selectable table, JSON, and TSV output formats to CLI commands.
- Added category and subcategory catalog views with case-insensitive filtering.
- Added an MCP tool for listing and querying catver categories, subcategories, and entries.
- Added MCP tools for showing and filtering MAME XML metadata without a ROM folder.
- Added ROM collection auditing, source cache management, and shell completion generation.
- Added TSV output, header control, sorting, and common catalog selectors.
- Added missing-ROM names to `rom stats` and repeatable category and subcategory filters.

### Changed

- Changed the Cargo workspace layout to keep all application crates under `src/`.
- Changed the CLI startup banner to a four-color ASCII-art ArcadeJanitor logo.
- Renamed ArcadeJanitor to ArcadeJanitor.
- Changed CI to run the core, CLI, and MCP integration test suites explicitly.
- Documented ArcadeJanitor's focus on simple, agent-friendly ROM folder cleanup.
- Replaced the unpublished CLI with a consistent resource-first `rom`, `catalog`,
  `category`, and `source` command structure.
- Clarified `rom stats` category output with total, available, missing, and unmatched counts.
- Added comma-separated values for the repeatable `--category` selector, including
  PowerShell array-style input.
- Added category and subcategory columns to ROM move and delete output.
- Changed ROM move, delete, and cache clearing to preview by default and require
  `--execute` before modifying files.
- Changed metadata source and output controls into global options with environment-variable
  support.
- Standardized CLI output and diagnostics for reliable use in scripts.

### Fixed

- Fixed release publication when attaching platform packages.
- Fixed metadata downloads panicking when ROM commands run without an existing catver cache.
- Fixed CI and release workflows to use Node.js 24-compatible actions and avoid
  warnings from an unused Homebrew tap on macOS runners.
- Fixed source cache-clear previews to consistently report the requested clear action.
- Fixed CLI workspace builds after adding category data to operation output.
- Fixed `--include-mechanical` filtering so it can include non-runnable mechanical entries.
- Fixed move and delete output to report accurate source and destination paths and preview
  state.
- Fixed collection scans to distinguish uncatalogued archives from known non-runnable MAME
  entries.
- Fixed metadata refresh validation and deterministic category-entry output.

[unreleased]: https://github.com/PlagueHO/arcade-janitor/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/PlagueHO/arcade-janitor/releases/tag/v0.1.0
