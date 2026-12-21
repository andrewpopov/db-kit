# db-kit project guidelines

`@andrewpopov/db-kit`: fleet database toolkit. Opens SQLite (`better-sqlite3`) or Postgres (`pg.Pool`) from a `DATABASE_URL` with fleet-standard settings and a log-safe description, declares per-column codecs, clones SQLite to Postgres and back (`db-kit clone`), routes pooled connections (`db-kit pool`) and tests on both dialects. Fleet rules live in `packages-meta`; personal workflow rules load from `~/proj/CLAUDE.md`. Prisma apps keep `@andrewpopov/prisma-tools` for provider selection.

## Commands and gates

Run tests, typechecks and builds through `lane run --repo db-kit --lane default -- <cmd>` (`~/proj/CLAUDE.md`, *Tests and lanes*). `.lane-broker.json` declares lanes `default` (4 cores, remote) and `prepush`.

| Command | What it does |
|---|---|
| `npm test` | `vitest run`, including real-Postgres tests (`embedded-postgres`, temp dir, random port); never skip them |
| `npm run typecheck` | `tsc --noEmit -p tsconfig.typecheck.json` |
| `npm run compile` | `rm -rf dist && tsc` |
| `npm run verify:dist-fresh` | fails when committed `dist/` differs from a fresh build; commit `src/` and `dist/` first |
| `npm run verify:pack` | packs and smoke-tests the entries |
| `npm run verify:pool` | `scripts/verify-pooling.mjs` |
| `npm run audit:runtime`, `npm run audit:development` | `npm audit` at `--audit-level=high` |
| `npm run verify` | typecheck, test, compile, verify:dist-fresh, verify:pack, both audits |
| `npm run hooks` | once per clone: sets `core.hooksPath` to `.githooks` |

`.githooks/pre-push` runs the same chain. `dist/` is tracked: consumers install from a git tag, so run `npm run compile` after any `src/` change. Release: `npm run release:note` writes a fragment in `.changes/unreleased/`; follow `RELEASING.md`.

## Architecture rules

The numbered rules and the test that guards each are in [`docs/architecture/rules.md`](../docs/architecture/rules.md). Layout, one line per area:

- `src/url.ts`, `src/sqlite.ts`, `src/postgres.ts`, `src/open.ts`, `src/errors.ts`, `src/health.ts`: config, the two `open*` functions, `DbKitError` and `scrubError`.
- `src/drizzle.ts`, `src/prisma.ts`: subpaths so `drizzle-orm` stays an optional peer and Prisma is never imported.
- `src/codecs/`: the manifest, codec implementations, NULL rule, introspection and validation.
- `src/clone/`: snapshot, catalog reads, refusal rules, plan, execute, verify, reverse, export; `src/clone.ts` is the `./clone` entry. `scripts/clone-perf.mjs` is the throughput harness.
- `src/testing/`: `startTestPostgres`, `describeEachDialect`, `compareSchemas`; its `fixtures/` run only in a child vitest and are not built. `src/test-support/embedded-pg.ts` is this repo's own wrapper.
- `src/pooling.ts`, `src/pooling-cli.ts`: pool routing and the PgBouncer renderer.

## Conventions

- ESM only (`"type": "module"`, NodeNext). `better-sqlite3` stays `^13` (older aborts on Node 24.19+).
- A new export goes in the entry file, in `package.json` `exports` if it is a new subpath, and in the README `## API` section in the same change.
- Never skip the Postgres tests: a skipped dialect is rot.
- No `any`; TypeScript only.

## Pointers

- Usage, defaults and every export: `README.md` (`## API`, then one section per area). Docs map: [`docs/README.md`](../docs/README.md).
- Contribution and release: `RELEASING.md`, `CHANGELOG.md`.
- Fleet package standards: `agent_brain/knowledge/shared-package-standards.md`.
