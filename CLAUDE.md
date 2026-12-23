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
```

`standalone-runtime/` holds the Scala template injected around user programs. The frontend imports it directly, so the
frontend needs no sbt step.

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
