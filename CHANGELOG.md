# Changelog

## [Unreleased]

## [0.1.10] - 2026-12-12

- Compatibility: the bundle patch now mounts the current package name `@perrylink/dsh-research-suite`; the old `dsh-research-suite-plugin` specifier stopped resolving after the rename (found by a real profile activation smoke).


## [0.1.9] - 2026-12-12

- Release line advances 0.1.2 -> 0.1.9: the repository already carries git tags v0.1.0-v0.1.8 for the earlier dsh-research-suite-plugin identity, so reusing v0.1.2 would collide with an existing tag. This compatibility release moves past the historical tag set without moving or deleting any tag.


## [0.1.2] - 2026-12-12

- Compatibility: verify against DeepSeek Harness 0.3.0-alpha.1 and refresh the five-language README verification stamps; declared ranges are aligned to 0.3.0-alpha.1 (engines.dsh/peers only gain >=0.3.0-0 <0.4.0-0 where the previous range did not already admit it).

## [0.1.1] - 2026-12-05

- Compatibility: declare DeepSeek Harness 0.2.3-alpha.4 support (>=0.2.3-0 <0.3.0-0 in engines.dsh and every @deepseek-ai/dsh-* peer range) and refresh README verification stamps.

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-11-10

### Added

- `dsh-research-suite-plugin`: one bundle layer for `dsh-research-core`,
  `dsh-doc-anchor`, `dsh-cite-verify`, `dsh-claim-check`, `dsh-statcheck`,
  `dsh-retraction-watch`, `dsh-repro-audit`, `dsh-sr-ledger`,
  `dsh-meta-analysis`, `dsh-manuscript-check`, `dsh-research-report` and
  `dsh-library`.
- `research_doctor`: read-only REP inspection (root, mounted services, journal
  line/malformed counts, sealed-record count and latest record, actionable
  hints). It never repairs or writes.
