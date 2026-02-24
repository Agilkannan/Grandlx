# Getting Started

## Installation

```bash
npm install -g grandlx
```

## Basic Workflow

### 1. Initialize (Optional)

```bash
grandlx init          # Interactive setup
grandlx init --auto   # Auto-detect
```

Creates `.grandlx/config.json` with your project context.

### 2. Scan

```bash
grandlx scan
```

Analyzes dependencies and displays conflicts with severity.

### 3. Understand

```bash
grandlx explain <package-name>
```

Shows the conflict, why it matters, obligations, and fix options.

### 4. Fix

```bash
grandlx fix <package-name> --with <alternative@version>
```

Applies the replacement and updates `package.json`.

## Output Formats

```bash
grandlx scan --format markdown > report.md
grandlx scan --format table
grandlx scan --format sbom > sbom.json
grandlx scan --json
```

## CI/CD Integration

```bash
# Fail on critical and high severities in CI
grandlx ci --fail-on critical,high --json > grandlx-report.json
```

## Viewing History

```bash
grandlx trend          # Show trends
grandlx trend --history   # Full scan history
```

