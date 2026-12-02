# Vendored anti-slop rules

These files are a copy of the generic rules from anti-slop, an MIT-licensed Oxlint plugin by Dillon Mulroy (`LICENSE` in this directory).

- Source: https://github.com/dmmulroy/anti-slop
- Source commit: `63dbb09f73438e550a6991dc6d778f979ffbf183` ("docs: recommend cloudflare/oxlint-config over anti-slop", 2026-11-20)
- Copied on: 2026-12-02

The files were copied by hand from that commit's `src/` directory. No installer skill was run. Every copied file is byte-for-byte the upstream file, except `index.ts`, which registers only the rules this project keeps.

## Why only six rules are here

`@cloudflare/oxlint-config` 0.2.0 already enables 12 of anti-slop's 18 generic rules. It gets them from the `quality` plugin in its base config, `@nkzw/oxlint-config`, which is a copy of anti-slop adapted from commit `13909c9`. Those 12 rules are not copied again, because two copies would report every finding twice. The other six rules have no equivalent in the preset, so they are vendored here and enabled in `oxlint.config.ts`.

Anti-slop's Effect rules (`src/effect/`) are not copied. This project does not use Effect.

## Account of the 18 generic rules

| Anti-slop rule | Status | Where it is enabled |
| --- | --- | --- |
| `no-array-filter-map` | Covered by preset rule `quality/no-array-filter-map` | `@cloudflare/oxlint-config` |
| `no-reduce-accumulator-copy` | Covered by preset rule `quality/no-reduce-accumulator-copy` | `@cloudflare/oxlint-config` |
| `no-chained-type-assertions` | Covered by preset rule `quality/no-chained-type-assertions` | `@cloudflare/oxlint-config` |
| `no-conditional-empty-object-spread` | Covered by preset rule `quality/no-conditional-empty-object-spread` | `@cloudflare/oxlint-config` |
| `no-known-value-widening` | Covered by preset rule `quality/no-known-value-widening` | `@cloudflare/oxlint-config` |
| `no-module-mocking` | Vendored: `rules/no-module-mocking.ts` | `oxlint.config.ts` as `anti-slop/no-module-mocking` |
| `no-object-parameters` | Covered by preset rule `quality/no-object-parameters` | `@cloudflare/oxlint-config` |
| `no-reflect-apply` | Covered by preset rule `quality/no-reflect-apply` | `@cloudflare/oxlint-config` |
| `no-reflect-get` | Covered by preset rule `quality/no-reflect-get` | `@cloudflare/oxlint-config` |
| `no-runtime-typeof` | Vendored: `rules/no-runtime-typeof.ts` | `oxlint.config.ts` as `anti-slop/no-runtime-typeof` |
| `no-shape-in-symbol-names` | Vendored: `rules/no-shape-in-symbol-names.ts` | `oxlint.config.ts` as `anti-slop/no-shape-in-symbol-names` |
| `no-unknown-parameters` | Vendored: `rules/no-unknown-parameters.ts` | `oxlint.config.ts` as `anti-slop/no-unknown-parameters` |
| `no-unknown-returns` | Covered by preset rule `quality/no-unknown-returns` | `@cloudflare/oxlint-config` |
| `no-unknown-type-aliases` | Covered by preset rule `quality/no-unknown-type-aliases` | `@cloudflare/oxlint-config` |
| `no-unsafe-dictionary-type` | Covered by preset rule `quality/no-unsafe-dictionary-type` | `@cloudflare/oxlint-config` |
| `no-widen-then-assert` | Covered by preset rule `quality/no-widen-then-assert` | `@cloudflare/oxlint-config` |
| `require-readable-spacing` | Vendored: `rules/require-readable-spacing.ts` and `vendor/eslint-stylistic/` | `oxlint.config.ts` as `anti-slop/require-readable-spacing` |
| `require-safety-comment-for-type-assertion` | Vendored: `rules/require-safety-comment-for-type-assertion.ts` | `oxlint.config.ts` as `anti-slop/require-safety-comment-for-type-assertion` |

The preset also enables `oxc/no-accumulating-spread`. Anti-slop's README recommends enabling that native rule next to its reducer rules, so it is not a copied rule.

Each of the 18 rules was checked on 2026-12-02 by linting a probe file outside the repository with `oxlint.config.ts`. Each one reported a finding under the name in the table. Preset rules show up in the output as `quality(...)` and vendored rules as `anti-slop(...)`.

## What is in this directory

- `index.ts`: the plugin entry point. It registers the six vendored rules and nothing else.
- `rules/`: the six vendored rules, unchanged.
- `shared/scope.ts`, `shared/function-parameters.ts`: helpers the vendored rules import. `no-module-mocking` needs the first. `no-unknown-parameters` needs the second.
- `vendor/eslint-stylistic/`: the padding-line rule that `require-readable-spacing` wraps, with its MIT license and `UPSTREAM.md` provenance from anti-slop. The `LICENSE` file there must stay with every copy.
- `LICENSE`: anti-slop's MIT license.

Anti-slop's unit tests and skill are not copied. The lint command is the check that these rules still load and report.

## Keeping this copy current

Oxlint and `@oxlint/plugins` must stay at the same exact version, because `rules/*.ts` import from `@oxlint/plugins`. Both are pinned in `package.json`. Upgrading either one means checking this copy against the new version.

To update the vendored rules, copy them again from a newer anti-slop commit, then update the commit hash and the table above. The preset's `quality` rules come from a different anti-slop commit and change when `@cloudflare/oxlint-config` changes, so re-read the table when the preset is upgraded.
