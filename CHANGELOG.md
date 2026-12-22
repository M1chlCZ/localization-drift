# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- The dependency canary tests the latest TypeScript 6.x release because
  TypeScript 7 removed the compiler API the scanner uses.

## [0.3.0] - 2026-12-03

### Added

- `--baseline FILE` suppresses findings already listed in a previous `--json`
  run. Entries match by path, kind and message; duplicates are counted. The
  exit code reflects only the remaining findings, so an adopted repository can
  gate on new drift. The flag cannot be combined with `--fix`.
- `--markdown` prints a Markdown findings table for a job summary or a pull
  request comment. A clean run prints `No localization findings.`
- The command rejects more than one output format with a single message.

### Changed

- The GitHub Action example uses the canonical repository casing and the
  current `v0.3.0` tag.

## [0.2.0] - 2026-10-13

### Added

- `--fix` annotates every reported finding with the exception marker and a
  `TODO: localize` reason. All edits are computed before the first write, line
  endings and indentation are preserved, a second run changes nothing, and the
  edited files are summarized on stderr. Inside JSX children the marker is
  written as a JSX comment.
- Configuration field `allowlist` suppresses findings whose message text
  matches a `pattern` entry that carries a non-empty `reason`. An invalid
  regular expression or a missing reason is a configuration error and exits
  with status 2.
- `--sarif` prints one SARIF 2.1.0 document instead of text lines.
- The sibling exception marker
  `// localization-audit: allow-next-line -- <reason>` is accepted in addition
  to the configured `localization-drift` marker.
- The JSX comment marker form (`{/* localization-drift: allow-next-line -- <reason> */}`)
  is accepted and used by `--fix` inside JSX children.
