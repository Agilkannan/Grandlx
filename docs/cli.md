# Command Reference

## grandlx init

Create or update project configuration.

```bash
grandlx init                # Interactive mode
grandlx init --auto         # Auto-detect without prompts
grandlx init --strict       # Disable heuristics
```

Creates `.grandlx/config.json` with project context (license, intent, distribution model, linking model).

## grandlx scan

Analyze dependencies for license conflicts.

```bash
grandlx scan                        # Standard output
grandlx scan --json                 # JSON for tooling
grandlx scan --format markdown      # Markdown report
grandlx scan --format table         # Table view
grandlx scan --format sbom          # CycloneDX SBOM
grandlx scan --format summary       # GitHub Actions summary
grandlx scan --diff                 # Compare with previous scan
grandlx scan --hotspots             # Show risk contributors
grandlx scan --confidence           # Show license confidence
```

**Exit codes:**
- `0` - No blocking conflicts
- `1` - Blocking conflicts found
- `2` - Error

## grandlx explain

Show detailed explanation for a conflict or license.

```bash
grandlx explain <package-name>   # Explain by package
grandlx explain <conflict-id>    # Explain by conflict ID
grandlx explain <license>        # Explain license obligations
```

Displays:
- Conflict details and severity
- Why the conflict exists
- License obligations
- Dependency path showing how risk entered the graph
- Ranked fix options with effort and impact

## grandlx fix

Apply fixes for license conflicts.

```bash
grandlx fix <package> --with <alternative@version>              # Apply fix
grandlx fix <package> --with <alternative@version> --dry-run    # Preview
grandlx fix <package> --with <alternative@version> --pr         # Generate PR description
```

**Requirements:**
- The `--with` option is required
- You specify the replacement package and version
- Example: `grandlx fix gpl-package --with mit-alternative@2.0.0`

**Workflow:**
1. Run `grandlx scan` to identify conflicts
2. Run `grandlx explain <package>` to understand the conflict
3. Identify a compatible alternative package
4. Preview: `grandlx fix <package> --with <alternative@version> --dry-run`
5. Apply: `grandlx fix <package> --with <alternative@version>`
6. Run `npm install` (or equivalent) to update lockfiles

## grandlx obligations

Display license obligations in plain English.

```bash
grandlx obligations <license>
```

Example:
```bash
grandlx obligations GPL-3.0
```

## grandlx badge

Generate compliance status badges.

```bash
grandlx badge                           # Markdown format (default)
grandlx badge --format html             # HTML badge
grandlx badge --format rst              # reStructuredText
grandlx badge --format url              # Badge URL only
grandlx badge --style flat-square       # Badge style
```

## grandlx trend

View local risk history.

```bash
grandlx trend                     # Show trends
grandlx trend --history           # Full history
grandlx trend --clear             # Clear history
```

Shows risk direction (improving, worsening, stable) based on local scan history.

## grandlx ci

Run scan in CI mode and fail based on severity levels.

```bash
grandlx ci                                # Default: fail on critical,high
grandlx ci --fail-on critical,high,medium # Custom fail levels
grandlx ci --fail-on none                 # Never fail (report only)
```

Outputs JSON by default. No emojis or decorative output is used.


