# Grandlx

[![npm version](https://img.shields.io/npm/v/grandlx.svg)](https://www.npmjs.com/package/grandlx)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)

An offline CLI that analyzes dependency license data and explains risk and impact. Runs locally and does not make network requests.

## What Grandlx Does

Grandlx answers the core question: **Which single change removes the most license risk?**

It scans your dependency graph, detects license conflicts, traces how conflicts propagate through transitive dependencies, and ranks fixes by causality: the package that, if removed or replaced, eliminates the most risk.

- **Offline**: No cloud, no API calls, no tracking
- **Deterministic analysis**: Same dependencies and config produce the same findings
- **Transparent**: Shows entry points, propagation paths, and impact
  Fix ranking is informational; you choose what to change.

## Capabilities

- **JavaScript scanning**: npm/Yarn/pnpm lockfiles
- **Conflict path visualization**: Full dependency chains with entry-point markers
- **Causal impact analysis**: See which packages contribute most risk
- **Diff-aware scans**: Compare scans to detect what changed and why
- **License confidence**: Understand why each license was assigned and where it came from
- **Ranked fixes**: Upgrades first, then replacements ranked by impact
- **Risk hotspots**: Find the dependencies and contexts that create most risk
- **Plain-English obligations**: Understand what each license requires
- **Local history and trends**: Track risk over time without cloud storage
- **Multiple export formats**: Text, JSON, markdown, table, GitHub summary, CycloneDX SBOM

## Install

```bash
npm install -g grandlx
```

## Quick Start

```bash
grandlx init          # Detect project intent and create config
grandlx scan          # Analyze dependencies
grandlx explain foo   # Show path, severity, obligations, fixes
grandlx fix foo --with alternative@1.0.0  # Apply a fix
```

## Commands

- `grandlx init [--auto] [--strict]` - Set project intent; `--strict` disables heuristics
- `grandlx scan [--json|--format markdown|table|sbom|summary] [--diff] [--hotspots] [--confidence] [--hints]` - Scan dependencies
- `grandlx explain <package|conflict-id|license>` - Show conflict details, path, obligations
- `grandlx fix <package> --with <pkg@ver>` - Generate and apply fixes
- `grandlx obligations <license>` - Explain license obligations
- `grandlx badge` - Generate status badges
- `grandlx trend` - View local risk history

## Output Formats

- **Text** (default): Human-readable CLI output
- **JSON**: `--json` for automation and tooling
- **Markdown**: `--format markdown` for reports
- **Table**: `--format table` for terminals
- **SBOM**: `--format sbom` exports CycloneDX 1.4 for supply chain management
- **GitHub Summary**: `--format summary` for GitHub Actions

## How Fixes Work

1. **Upgrade-first**: If a better-licensed version exists, it's recommended first
2. **Ranked alternatives**: Replacements are ranked by causal impact (how much risk removal)
3. **Explicit control**: You decide the replacement; the tool shows impact
4. **Effort and rationale**: Each fix explains the work required and why it helps

## Determinism and Transparency

- **Offline by default**: No telemetry, no cloud, no registration
- **Deterministic analysis**: Findings (conflicts, severities, counts, risk score) are deterministic for a given lockfile and configuration
- **Metadata**: Timestamps and IDs are non-deterministic by default; set GRANDLX_DETERMINISTIC=1 to make them reproducible
- **Explainable scoring**: See why each license was detected and how it was classified

## Supported Ecosystem

- **JavaScript/TypeScript**: `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`

## Configuration

Grandlx stores project context in `.grandlx/config.json`:

```json
{
  "projectLicense": "MIT",
  "intent": "open-source",
  "distributionModel": "cli",
  "linkingModel": "static"
}
```

Create or update with `grandlx init`.

## What Grandlx Is / Is Not

Is:
- An offline CLI for analyzing dependency license data from lockfiles
- Deterministic within the documented scope
- Focused on explaining conflicts, paths, obligations, and impact

Is not:
- An enforcer or decision-maker
- A service, telemetry system, or networked tool
- A Python/Go license scanner

## Examples

See `examples/` for projects demonstrating scanning and reports.

## License

Apache-2.0. See [LICENSE](LICENSE).

