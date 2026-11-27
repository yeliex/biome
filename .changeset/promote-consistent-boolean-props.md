---
"@biomejs/biome": minor
---

Promoted [`useConsistentBooleanProps`](https://biomejs.dev/linter/rules/use-consistent-boolean-props/) from nursery to style. Run `biome migrate --write` to move per-rule nursery settings to style, or enable the rule under style if you enabled the entire nursery group.

Deprecated [`noImplicitBoolean`](https://biomejs.dev/linter/rules/no-implicit-boolean/) for removal in the next major release. Use `useConsistentBooleanProps` with `mode: "explicit"` for the same style.
