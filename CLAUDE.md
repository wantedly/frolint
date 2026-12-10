# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Monorepo of Wantedly's shared JavaScript/TypeScript linting and formatting packages, published to GitHub Packages only, under the `@wantedly` scope (`@wantedly/eslint-config-wantedly` etc.; directory names stay unscoped). Managed with Yarn workspaces, released via Changesets.

## Commands

```sh
yarn                     # install (yarn workspaces)
yarn build               # tsc -b for the TS package (eslint-plugin-wantedly)
yarn build:watch
yarn test                # pretest runs `yarn build` first, then one jest run over all packages (root `jest.projects`)
yarn test:update         # update jest snapshots across packages (does not build first)
yarn test:watch          # watch all packages
yarn lint                # eslint --cache (expects file args; lint-staged supplies them)
yarn format              # prettier --write (same; expects file args)
yarn clean               # remove packages/*/node_modules, lib, and tsbuildinfo
```

Run a single package's tests from its directory (jest is hoisted to the root):

```sh
cd packages/eslint-plugin-wantedly
yarn jest src/rules/__tests__/graphql-operation-name.test.ts -t "Operation name"
```

`yarn build` must run before testing `eslint-plugin-wantedly` — it compiles `src/` to `lib/`, and `main` points at `lib/`.

Lint/format is enforced through husky `pre-commit` → `lint-staged` (`yarn format` + `yarn lint` on staged `*.{ts,tsx,js,mjs}`), and CI reruns lint-staged over the PR diff range.

## Release flow

Changesets, not manual version bumps. Add a changeset for any user-visible change:

```sh
yarn changeset
```

Pushing to `master` opens/updates a release PR (`.github/workflows/release.yml`); merging it runs `changeset publish`, which publishes to GitHub Packages through each package's `publishConfig.registry`. Nothing goes to npm; the unscoped npm packages are frozen at their last versions.

Internal dependencies use the scoped names (`@wantedly/eslint-plugin-use-macros`, `@wantedly/eslint-plugin-wantedly`). Yarn links them to the workspace locally; consumers resolve them from GitHub Packages.

## Architecture

Five packages, layered — a change to a lower layer ripples upward:

- `prettier-config-wantedly` — `index.json`, the Prettier config. No build, no tests.
- `eslint-plugin-use-macros` (plain JS) — rules forcing `.macro` imports for `graphql-tag` / `styled-components`. Rules built by a shared `createUseMacro.js` factory.
- `eslint-plugin-wantedly` (TypeScript) — opinionated GraphQL/Nexus rules.
- `eslint-config-wantedly` / `eslint-config-wantedly-typescript` (plain JS) — flat-config rule sets consuming the two plugins above.

The `frolint` CLI package was deprecated and removed; its last version is the `frolint@4.0.0` tag. The repository keeps the name.

### ESLint configs

Each config package exports `{ base, react }` from `index.js` — arrays of flat-config objects, not a single object. `base.js` is the JS/TS core; `react.js` spreads `base` and adds React/React Hooks rules. The TypeScript variant layers `typescript-eslint` on top of the same shape.

The repo dogfoods its own configs: `eslint.config.mjs` imports `base` from both config packages.

Config tests are snapshot tests of the *resolved* config: `new ESLint({ baseConfig, overrideConfigFile: true }).calculateConfigForFile("test.ts")` → `toMatchSnapshot()`. Any rule change requires `yarn test:update`, and the snapshot diff is the review surface — check it. `eslint-config-wantedly-typescript` needs a custom jest resolver (`export_maps_resolver.js`) to handle package export maps.

### eslint-plugin-wantedly rules

Each rule file in `src/rules/` exports exactly two names, and `src/index.ts` registers them into the plugin's `rules` map:

```ts
export const RULE_NAME = "graphql-operation-name";
export const RULE: Rule.RuleModule = { meta: { ... }, create(context) { ... } };
```

Conventions across rules: options are merged over a `DEFAULT_OPTION` literal via `getOptionWithDefault` (most rules take `{ autofix: boolean }`, defaulting to `false`); `meta.docs.url` comes from `docsUrl(RULE_NAME)`; peer libraries (`graphql`, `@nexus/schema`) are probed with `require.resolve` in a try/catch and the rule returns `{}` when absent — never import them at the top level. Tests use `RuleTester` with `languageOptions`.

Scaffold a new rule (generates rule, test, and `docs/rules/<name>.md`):

```sh
yarn scaffdog generate eslint-plugin-wantedly-rule
```

⚠️ The scaffdog template (`.scaffdog/eslint-plugin-wantedly-rule.md`) is stale — it emits `new Linter().defineRule(...)` and legacy `RuleTester` parser options, which ESLint 9 dropped. Fix the generated output to match an existing rule such as `src/rules/graphql-operation-name.ts`. A new rule also needs a manual entry in `src/index.ts` and the package README's rule list.
