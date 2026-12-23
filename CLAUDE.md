# ScaFi Web

Online playground for ScaFi: a TypeScript frontend (`frontend-ts/`) that compiles Scala programs through Scastie and
simulates them in the browser. See `frontend-ts/README.md` for the architecture.

## Commands

Run these from `frontend-ts/`:

```bash
npm ci          # install the dependencies
npm run dev     # development server, at http://localhost:4173/web/
npm test        # unit tests; for a single file: npx vitest run src/state/app-store.test.ts
npm run build   # type-check and production build
npm run format  # format with Prettier
npm run lint    # lint with ESLint
```

`standalone-runtime/` holds the Scala template injected around user programs. The frontend imports it directly, so the
frontend needs no sbt step.

## TypeScript style

- Prettier decides the formatting and ESLint the code rules. Do not format by hand, and do not disable a rule without a
  comment that explains why.
- Do not add new uses of `any`: prefer a precise type, or `unknown` with a check. The existing ones are listed in
  `eslint-suppressions.json`; after removing some, run `npx eslint . --prune-suppressions`.
- Prefix the parameters you must declare but do not use with `_`.
- Use `import type` for imports used only as types.
- Put tests next to the code they cover, as `*.test.ts`.

## Before pushing

CI runs these checks on every push, and a release is deployed only if they pass. Run them locally first, from
`frontend-ts/`:

```bash
npm run format:check && npm run lint && npm test && npm run build
```

CI also runs `sbt test` from the root. After opening a pull request, check the result with `gh pr checks`, and fix any
failure before asking for a review.

## Commits

Use [Conventional Commits](https://www.conventionalcommits.org): `<type>(<optional scope>): <description>`.

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`.
- Scopes, when they help: `frontend`, `runtime`.
- Write the description in the imperative, in lower case and without a final period.
- Keep messages short: a subject line only, with no long description.
- Do not attribute commits or pull requests to Claude: no `Co-Authored-By` or "Generated with" lines.
- Mark breaking changes with `!` before the colon.
- Make small, incremental commits: one logical change each, with the tests passing. Keep formatting-only changes in
  their own `style` commit.

Work on a branch and open a pull request against `master`. Its title follows the same convention, because it becomes
the commit message when the pull request is squashed.

## Language

Write code, comments and documentation in English.
