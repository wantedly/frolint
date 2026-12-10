# frolint - FROntend LINT

![Node CI](https://github.com/wantedly/frolint/workflows/Node%20CI/badge.svg)

This is a monorepo that contains our common linting and formatting configurations for Wantedly's javascript projects.

The `frolint` CLI is deprecated and has been removed from this repository. Its last version is [4.0.0](https://github.com/wantedly/frolint/tree/frolint%404.0.0/packages/frolint). Use [husky](https://typicode.github.io/husky/) and [lint-staged](https://github.com/lint-staged/lint-staged) with the ESLint and Prettier configs below instead.

## Packages

- [@wantedly/eslint-config-wantedly-typescript](https://github.com/wantedly/frolint/tree/master/packages/eslint-config-wantedly-typescript)
- [@wantedly/eslint-config-wantedly](https://github.com/wantedly/frolint/tree/master/packages/eslint-config-wantedly)
- [@wantedly/eslint-plugin-use-macros](https://github.com/wantedly/frolint/tree/master/packages/eslint-plugin-use-macros)
- [@wantedly/eslint-plugin-wantedly](https://github.com/wantedly/frolint/tree/master/packages/eslint-plugin-wantedly)
- [@wantedly/prettier-config-wantedly](https://github.com/wantedly/frolint/tree/master/packages/prettier-config-wantedly)

## Installation

The packages are published to [GitHub Packages](https://github.com/orgs/wantedly/packages?repo_name=frolint) only, under the `@wantedly` scope. Point the scope at GitHub Packages in your project's `.npmrc`:

```
@wantedly:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}
```

`NODE_AUTH_TOKEN` must be a token with the `read:packages` scope (in GitHub Actions, `secrets.GITHUB_TOKEN` with `packages: read`). Then install as usual:

```sh
yarn add -D @wantedly/eslint-config-wantedly-typescript @wantedly/prettier-config-wantedly
```

The unscoped packages on npm (`eslint-config-wantedly` and so on) are no longer updated.

## How to contribute

PRs are welcome, see the current issues open.

This is a [Yarn workspaces](https://classic.yarnpkg.com/en/docs/workspaces/) monorepo, and releases are managed with [Changesets](https://github.com/changesets/changesets). Merging the release PR publishes the changed packages to GitHub Packages.

Clone the repository and run

```sh
yarn
```

Running Tests:

```sh
# Runs all unit tests
yarn test

# Runs all unit tests with updating snapshots
yarn test:update
```

## License

MIT
