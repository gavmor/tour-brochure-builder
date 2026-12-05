# Oxc migration status

Oxlint 1.96.0 and Oxfmt 0.81.0 are the only lint and format gates. Biome is
gone: `biome.json`, the `@biomejs/biome` dev dependency and the supplemental
`biome check` step in `pnpm lint`. Versions are pinned. `pnpm lint` is
`oxlint src/`; `pnpm fmt` / `pnpm fmt:check` write and check `src/` with Oxfmt.

## What Biome covered and Oxlint/Oxfmt do not

Accepted deliberately; this was a cutover, not a rule-by-rule translation.

- Biome's `recommended` lint preset. Oxlint's default `correctness` category
  differs from it; `typescript/no-non-null-assertion` is explicitly enabled
  because Biome's `noNonNullAssertion` was the one rule actually firing.
- CSS diagnostics. Nothing lints CSS now. The four
  `biome-ignore lint/complexity/noImportantStyles` directives in
  `src/brochure/brochure.css` suppressed a rule that no longer runs here; they
  are kept as plain comments because the reasoning for each `!important` is
  still worth reading.
- The organize-imports assist. Oxfmt's import sorting is disabled explicitly,
  so nothing sorts imports.

## Configuration notes

The Oxfmt configuration was generated with `pnpm exec oxfmt --migrate biome`.
It maps the two-space Biome configuration and defaults, with import and package
sorting disabled explicitly. Both commands target `src/` as the old
`biome check src/` did; Oxfmt also respects `.gitignore`/`.prettierignore`, so
future changes to ignore files need review. Oxlint warnings do not fail the
command, matching the old warning behaviour.

Baseline at conversion: `pnpm lint` checked 90 files with one
`noNonNullAssertion` warning. `oxfmt --check src/` then found only
`src/fonts/fonts.css`; its Unicode-range wrapping was reformatted and its
generator updated. No import sorting or blanket lint fixes were applied. Oxlint
additionally reports four `unicorn/no-useless-spread` warnings.

Review formatter output and scope again when either tool is upgraded. CI runs
lint, the non-writing formatting check, typecheck, tests and build separately.
