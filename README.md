# @andrewpopov/db-kit

Fleet database toolkit: open **SQLite** or **Postgres** from a `DATABASE_URL` with fleet-standard settings, describe the connection without leaking its password, declare per-column codecs, clone SQLite to Postgres and back, route pooled connections and test on both dialects.

ESM-only, Node `^22.12 || ^24 || >=26`. Install from a git tag: `github:andrewpopov/db-kit#vX.Y.Z`.

Prisma apps keep using `@andrewpopov/prisma-tools` for provider selection; this kit is for Drizzle and raw-driver apps.

## API

```ts
import { openDatabase, parseDatabaseUrl, describe } from '@andrewpopov/db-kit';
import { drizzleFor } from '@andrewpopov/db-kit/drizzle'; // needs the optional drizzle-orm peer

const handle = openDatabase(process.env.DATABASE_URL!, {
  postgres: { applicationName: 'zirkbot' }, // required for postgres URLs
  sqlite: { busyTimeoutMs: 5000 },
});
console.log(describe(parseDatabaseUrl(process.env.DATABASE_URL!))); // postgres://app:***@db:5432/zirk?sslmode=verify-full
await handle.health(); // { ok, latencyMs, error? } never throws
const db = drizzleFor(handle); // BetterSQLite3Database | NodePgDatabase (narrow `handle.dialect` for the exact type)
await handle.close(); // idempotent
```

Every runtime export of every `package.json` `exports` entry, from source. ESM-only. Recipes for the codec manifest, clone, export and testing follow in their own sections.

| Entry | Source | Notes |
|---|---|---|
| `.` | `src/index.ts` | Open, parse, describe, codecs, pool routing. Loads `better-sqlite3`, `pg` and `zod` |
| `./drizzle` | `src/drizzle.ts` | Needs the optional peer `drizzle-orm` |
| `./prisma` | `src/prisma.ts` | Runs the app's own `prisma` binary; no Prisma dependency |
| `./clone` | `src/clone.ts` | SQLite to Postgres clone, Postgres to SQLite reverse clone and export |
| `./testing` | `src/testing.ts` | Needs the optional peers `embedded-postgres` and (for `describeEachDialect`) `vitest` |
| `./pooling` | `src/pooling.ts` | Same names as the pooling exports of `.` |

The package also ships the `db-kit` binary (`dist/bin.js`): `db-kit clone ...` (see *Clone*) and `db-kit pool (plan|render) --config <manifest.json> [--output-dir <new-private-directory>]` (see *Shared PgBouncer defaults*). Any other first argument prints a usage line and exits 2.

### `.` (root)

**Open.**
- `openDatabase(url: string, opts: OpenDatabaseOptions = {}): DatabaseHandle`: parses `url` and dispatches on the dialect. Throws `DbKitError('INVALID_OPTIONS')` `postgres options (with applicationName) are required for a Postgres URL` when a Postgres URL has no `opts.postgres`. Also throws `DbKitError` with `INVALID_DATABASE_URL` (unparseable URL), `INVALID_OPTIONS` (bad `busyTimeoutMs`, pool or Postgres options), `SQLITE_OPEN_FAILED` (the file cannot be opened) and `SQLITE_PRAGMA_UNVERIFIED` (a requested pragma did not take effect).
- `openDatabaseFromEnvironment(env, opts: OpenDatabaseOptions & PoolRoutingOptions = {}): DatabaseHandle`: `openDatabase(runtimeDatabaseUrl(env, opts), opts)`. A Postgres runtime needs `POOLED_DATABASE_URL` (see `runtimeDatabaseUrl`).
- `openSqlite(config: SqliteConfig, opts: SqliteOptions = {}): SqliteHandle`: opens with `journal_mode=WAL` (not requested when `readonly`; in-memory databases report `memory`), `busy_timeout`, `foreign_keys=ON`, `synchronous=NORMAL`, each read back. `busyTimeoutMs` defaults to `DEFAULT_BUSY_TIMEOUT_MS` (5000), `readonly` to `false`. Throws `INVALID_OPTIONS` `busyTimeoutMs must be a non-negative integer`; `SQLITE_OPEN_FAILED` `Could not open SQLite database <path>: <reason>`; `SQLITE_PRAGMA_UNVERIFIED` `SQLite pragma <name> did not take effect: expected <x>, read back <y>` (the handle is closed first).
- `openPostgres(config: PostgresConfig, opts: PostgresOptions): PostgresHandle`: builds a lazy `pg.Pool` (the first connection happens on first use). Defaults: `statementTimeoutMs` 30000 (`DEFAULT_STATEMENT_TIMEOUT_MS`; `0` disables), `poolSize` 10, `idleTimeoutMs` 30000, `connectionTimeoutMs` 10000, `healthTimeoutMs` 5000, `codecSession` `false`; `tlsCa` and `onPoolError` have no default. Throws `INVALID_OPTIONS` `applicationName is required for Postgres connections`, `<name> must be a non-negative integer` (for the four timeouts), or `poolSize must be a positive integer`. Pool errors reach `onPoolError` scrubbed of the password.
- Handles: `SqliteHandle { dialect: 'sqlite', db: better-sqlite3 Database, health(), close() }` and `PostgresHandle { dialect: 'postgres', pool: pg.Pool, health(), close() }`. `health(): Promise<HealthResult>` never throws; a Postgres probe uses a throwaway client bounded by `healthTimeoutMs` and returns `error: '<described url>: <reason>'`, `handle is closed` after `close()`. `close()` is idempotent (Postgres: concurrent calls share one shutdown).
- Types: `DatabaseHandle` (`SqliteHandle | PostgresHandle`), `OpenDatabaseOptions` (`sqlite?`, `postgres?`), `SqliteOptions` (`busyTimeoutMs`, `readonly`), `SqliteHandle`, `PostgresOptions` (`applicationName`, `statementTimeoutMs`, `poolSize`, `codecSession`, `idleTimeoutMs`, `connectionTimeoutMs`, `healthTimeoutMs`, `tlsCa`, `onPoolError`), `PostgresHandle`, `HealthResult` (`ok`, `latencyMs`, `error?`).
- Constants: `DEFAULT_BUSY_TIMEOUT_MS` = 5000, `DEFAULT_STATEMENT_TIMEOUT_MS` = 30000.

**URL.**
- `parseDatabaseUrl(url: string): DatabaseConfig`: forms are in *URL forms*. Throws `DbKitError('INVALID_DATABASE_URL')` with a message `Invalid DATABASE_URL: <reason>` that never contains the URL.
- `describe(config: DatabaseConfig | string): string`: `sqlite:<path>` or `postgres://[user[:***]@]host:port/database?sslmode=<mode>`. A string that does not parse is reduced to `scheme://[***@]host`, or `<unparseable DATABASE_URL>`.
- `DatabaseConfigSchema`: the zod schema, a discriminated union on `dialect`. `SSL_MODES`: `['disable', 'require', 'verify-ca', 'verify-full']`.
- Types: `DatabaseConfig`, `SqliteConfig` (`path`, `inMemory`), `PostgresConfig` (`host`, `port`, `database`, `user?`, `password?`, `sslmode`), `SslMode`.

**Errors.**
- `DbKitError` (`new DbKitError(code: DbKitErrorCode, message: string, options?: { cause?: unknown })`): `code`, `name = 'DbKitError'`. `DbKitErrorCode` is one of `INVALID_DATABASE_URL`, `INVALID_OPTIONS`, `SQLITE_PRAGMA_UNVERIFIED`, `SQLITE_OPEN_FAILED`, `INVALID_MANIFEST`, `CODEC_NULL`, `CODEC_INVALID`, `CODEC_LOSSY`, `CLONE_REFUSED`, `CLONE_OUTCOME`, `TEST_POSTGRES_START_FAILED`.

**Pool routing.**
- `runtimeDatabaseUrl(env, options: PoolRoutingOptions = {}): string`: picks the URL for `purpose` (`'runtime'` default, `'migration'`, `'backup'`, `'session'`) and `pooling` (`'required'` default, `'preferred'`, `'off'`). `DATABASE_URL` is required; a `file:` or `sqlite:` URL is returned as is. A non-`runtime` purpose or `pooling: 'off'` returns `DATABASE_URL`. Otherwise `POOLED_DATABASE_URL` is returned; when it is unset, `'preferred'` returns `DATABASE_URL` and `'required'` throws. Throws `INVALID_OPTIONS`: `DATABASE_URL is required`, `POOLED_DATABASE_URL is required for PostgreSQL runtime connections`, `Pooled connection must preserve the direct database, credentials and schema`, `Unsupported connection purpose or pooling policy`, `A PostgreSQL URL is required`.
- `renderPgBouncer(options: PgBouncerOptions): PgBouncerFiles`: pure renderer, never writes files or prints secrets. Returns `{ config, auth, runtimeUrls, serverConnectionCap }` (`config` and `auth` are sensitive: install with mode 0600). Defaults: `listenPort` 6432, `maxClientConnections` 200, `authFile` `/etc/db-kit-pool/users.txt`, `socketDirectory` `/run/db-kit-pool`; per database `poolSize` 5, `reservePoolSize` 2, `maxServerConnections` `poolSize + reservePoolSize`. Throws `INVALID_OPTIONS` for an empty database list, a name that is unsafe, duplicated or different from its upstream database, a missing upstream user or password, conflicting credentials for one role, a pool larger than its cap or the client limit, caps above `serverConnectionBudget`, mixed upstream TLS modes, and `verify-ca` or `verify-full` without `serverTlsCaFile`.
- Types: `PoolRoutingOptions`, `PgBouncerDatabase` (`name`, `url`, `poolSize?`, `reservePoolSize?`, `maxServerConnections?`, `mode?`), `PgBouncerOptions` (`databases`, `serverConnectionBudget`, `listenPort?`, `maxClientConnections?`, `authFile?`, `socketDirectory?`, `serverTlsCaFile?`), `PgBouncerFiles`.

**Codec manifest** (see *Codec manifest*).
- `parseCodecManifest(input: unknown): CodecManifest`: validates and normalises; defaults `preserveText` and `preserveInteger` to `true`, `acceptSqliteNumeric` and `acceptSqliteDatetimeText` to `false`. Throws `INVALID_MANIFEST` `invalid codec manifest: <path>: <message>; ...`, never quoting a value.
- `CodecManifestSchema`: the zod schema behind it; a table entry `{ copy: false, reason }` moves to `skipped`.
- `buildCodecs(manifest: CodecManifest): ManifestCodecs`: `column(table, column): ColumnCodec` (throws `INVALID_MANIFEST` for an undeclared one) and `copyColumns(table): string[]` (declared, non-generated columns in manifest order). A `ColumnCodec` has `table`, `column`, `spec`, `nullable`, `generated`, `pgTypes`, `toPostgres(sqliteValue)`, `toSqlite(pgValue)` and `canonical(value, dialect)`; NULL passes through when `nullable`, else throws `CodecError('CODEC_NULL')`.
- `CodecError` (extends `DbKitError`): `code` is `CODEC_NULL`, `CODEC_INVALID` or `CODEC_LOSSY`; `table`, `column`, `reason`; message `<table>.<column>: <reason>`, never the value.
- `validateManifest(manifest, databases: IntrospectedDatabases): ManifestValidation`: `{ ok, issues, generated, report }`. Issue codes: `undeclared-table`, `undeclared-column`, `missing-table`, `missing-column`, `generated-undeclared`, `generated-mismatch`, `pg-type-mismatch`.
- `introspectSqlite(db: better-sqlite3 Database): IntrospectedSchema`: user tables only; generated columns (`hidden` 2 or 3) flagged.
- `introspectPostgres(pool, schema = 'public'): Promise<IntrospectedSchema>`: reads `information_schema`.
- `POSTGRES_CODEC_TYPES`: the `types` option for a `pg` query or client, returning `timestamp`, `timestamptz`, `date`, `json` and `jsonb` as raw text.
- Types: `CodecManifest`, `CodecManifestInput`, `ColumnSpec`, `TableSpec`, `ColumnCodec`, `ManifestCodecs`, `Dialect` (`'sqlite' | 'postgres'`), `PgValue`, `SqliteValue`, `IntrospectedColumn`, `IntrospectedSchema`, `IntrospectedDatabases`, `ManifestIssue`, `ManifestIssueCode`, `ManifestValidation`.

### `./drizzle`

- `drizzleFor(handle)`: `BetterSQLite3Database` for a `SqliteHandle`, `NodePgDatabase` for a `PostgresHandle`, either for a `DatabaseHandle`.
- `drizzleExportApp(options: DrizzleExportOptions): SqliteExportApp`: for `runExportSqliteCli`. Builds the template by running the SQLite migrations in `sqliteMigrationsFolder` and compares the Postgres ledger's `created_at` with the `when` of each entry in `postgresMigrationsFolder/meta/_journal.json`. `migrationsTable` defaults to `__drizzle_migrations`, `migrationsSchema` to `drizzle`; the ledger table is added to `skipTables`.
- Types: `DrizzleExportOptions` (`manifest`, `sqliteMigrationsFolder`, `postgresMigrationsFolder`, `migrationsTable?`, `migrationsSchema?`, `skipTables?`, `smoke?`).

### `./prisma`

- `prismaExportApp(options: PrismaExportOptions): SqliteExportApp`: builds the template with `prisma migrate deploy --schema <sqliteSchemaPath>` against `file:<path>` in the variable `databaseUrlEnv` (default `DATABASE_URL`), and compares `_prisma_migrations` rows that are finished and not rolled back with the directories of `postgresMigrationsDir` that hold a `migration.sql`. `_prisma_migrations` is added to `skipTables`. `prismaBin` defaults to the first `node_modules/.bin/prisma` found walking up from the schema directory; when none exists, building the template throws `prisma binary not found: no node_modules/.bin/prisma above <dir>; pass prismaBin`, and a failed deploy throws `prisma migrate deploy failed for the SQLite template:` plus the last 20 stderr lines.
- Types: `PrismaExportOptions` (`manifest`, `sqliteSchemaPath`, `postgresMigrationsDir`, `prismaBin?`, `databaseUrlEnv?`, `skipTables?`, `smoke?`).

### `./clone`

Every refusal is a `CloneRefusal` carrying a code from `CLONE_REFUSAL_CODES`; no driver text, value or URL leaves clone. `takeSnapshot`, `planClone`, `reverseClone` and `exportToSqlite` refuse `writers-not-stopped` unless the operator attests `writersStopped: true`.

- `planClone(options: PlanOptions): Promise<ClonePlan>`: snapshots the live SQLite file, scans it and reads the target in one `READ ONLY` transaction; reports every refusal in `plan.refusals` (`plan.ok` is true only when there are none). Throws `CloneRefusal` only when no plan can be built (writers not stopped, live file changed, snapshot failed, target unreachable). The snapshot is removed on every path. `maxSlotRetentionBytes` defaults to 5 GiB.
- `planFromSnapshot(snapshot: Snapshot, options: PlanOptions): Promise<ClonePlan>`: the same from a verified snapshot you already hold.
- `takeSnapshot(options: SnapshotOptions): Promise<Snapshot>`: refuses (`CloneRefusal`) without `writersStopped`, when the live file or its `-wal` or `-shm` changed while the snapshot ran, or when the copy fails integrity, foreign-key or encoding checks. The caller owns `snapshot.dispose()` (idempotent; removes the private 0700 temp directory).
- `executeClone(options: ExecuteOptions): Promise<CloneResult>`: one Postgres transaction: lock, preflight again under the locks, optional `TRUNCATE` (`truncate`), COPY, foreign-key restore, row-by-row verification, receipt, COMMIT. `dryRun` does everything, then ROLLBACK. Defaults: `lockTimeoutMs` 10000, `batchBytes` 1 MiB, `fetchRows` 5000, `commitPollMs` 30000. It writes only to the copied tables (loaded; emptied only with `truncate`), to the foreign keys of copied tables (dropped, then re-added with the same definition), and to the `db_kit` schema and `clone_receipt` table (created if missing, one receipt row). A dry run rolls all of it back. Throws `CloneRefusal` before COMMIT, or `CloneOutcomeError` when the COMMIT outcome is `aborted` or `unknown`.
- `reverseClone(options: ReverseOptions): Promise<ReverseResult>`: Postgres to a NEW SQLite file at `toSqlitePath` (refused if it, or its `-journal`, `-wal`, `-shm` or `.receipt.json`, exists). `fetchRows` defaults to 5000. `dryRun` leaves nothing at the path. The file appears only after verification; `result.warnings` lists steps that failed after publishing.
- `exportToSqlite(options: ExportToSqliteOptions): Promise<ExportToSqliteResult>`: builds the app's template in a `db-kit-export-*` temp directory (removed on every path), clears rows a migration seeded into copied tables (`templateRowsCleared`), checks the Postgres ledger against `app.ledger.expected()` (`ledger-mismatch`), runs `reverseClone`, then `app.smoke` on a copy of the result (a throw becomes the warning `smoke-open-failed: <message>`).
- `buildExportTemplate(app: SqliteExportApp, path: string): Promise<string[]>`: writes the template with `app.buildTemplate(path)`, then runs `DELETE FROM` on every table of `reverseManifestFor(app)` (and removes its `sqlite_sequence` row) in that template file only; returns the names of the tables that held rows.
- `reverseManifestFor(app: SqliteExportApp): CodecManifest`: the forward manifest with `app.skipTables` declared `copy: false`.
- `runCloneCli(argv, env, io: CliIo, deps = {}): Promise<number>`: the `db-kit clone` command; returns the exit code (0 success, 1 refused or failed, 2 usage, 3 reverse published with warnings, 4 COMMIT aborted, 5 COMMIT outcome unknown). Reads the target from `DB_KIT_TARGET_URL` and the reverse source from `DB_KIT_SOURCE_URL`, never argv.
- `runExportSqliteCli(argv, io: CliIo, env, app: SqliteExportApp, opts: ExportCliOptions = {}): Promise<number>`: the `export-sqlite` and `sqlite-template` commands (see *Export for an app*). `sourceUrlEnv` defaults to `DATABASE_URL`.
- `SOURCE_URL_ENV` = `DB_KIT_SOURCE_URL`, `TARGET_URL_ENV` = `DB_KIT_TARGET_URL`.
- `CLONE_REFUSAL_CODES`: the refusal-code allowlist (a `const` array; `CloneRefusalCode` is its element type). `describeRefusal(refusal: Refusal): string`: the safe printable text.
- `CloneRefusal` (extends `DbKitError`, code `CLONE_REFUSED`; `new CloneRefusal(refusal, message = describeRefusal(refusal))`): `refusal` holds `code` and, when relevant, `table`, `column`, `object`. `CloneOutcomeError` (code `CLONE_OUTCOME`; `new CloneOutcomeError('aborted' | 'unknown', runId, transactionId)`): `outcome`, `runId`, `transactionId`. `unknown` means inspect the target; never re-run blindly.
- `planToText(plan)`, `planToJson(plan)` (64-bit values as strings), `resultToText(result)`, `resultToJson(result)`, `reverseToText(result)`: renderers.
- `loadTopology(path: string): TopologyEntry[]`: reads the `--topology` JSON file; throws `CloneRefusal` `topology-invalid` for an unreadable or malformed file.
- `isProduction(identity: TargetIdentity, topology?): boolean`: false only when host, port, `systemIdentifier` and database all match an entry with `production: false`; anything else is production.
- `productionConfirmation(identity): string`: `host:port/database`, what `--confirm-production` must equal.
- Types: `CliIo` (`out(text)`, `err(text)`), `ClonePlan`, `PlanOptions`, `PlannedSequence`, `PlannedTable`, `TargetSummary`, `Snapshot`, `SnapshotOptions`, `Refusal`, `CloneRefusalCode`, `TopologyEntry`, `ExecuteOptions`, `CloneResult`, `ProgressEvent`, `TableResult`, `ReverseOptions`, `ReverseResult`, `ReverseTableResult`, `SqliteExportApp`, `ExportToSqliteOptions`, `ExportToSqliteResult`, `ExportCliOptions` (`sourceUrlEnv?`, `tlsCaFileEnv?`).

### `./testing`

- `startTestPostgres(options: StartTestPostgresOptions = {}): Promise<TestPostgres>`: a real Postgres in a temp directory on a free port with password auth. Returns `{ url, config, caPem, startupMs, stop() }`; `stop()` stops it and removes the data directory. A startup failure throws `TEST_POSTGRES_START_FAILED` with the server log; a missing optional peer throws `INVALID_OPTIONS` `Testing against Postgres needs the optional peer "embedded-postgres": install it as a devDependency (npm i -D embedded-postgres)`.
- `createTestDatabase(server: TestPostgres): Promise<TestDatabase>`: a fresh database on that server: `{ name, url, config, release() }`; `release()` drops it, terminating open connections, and is idempotent.
- `postgresUrl(config: PostgresConfig, database = config.database): string`: the URL of `config` against another database.
- `describeEachDialect(name: string, fn: (context: DialectContext) => void, options: DescribeEachDialectOptions = {}): void`: `describe('<name> [sqlite]')` and `describe('<name> [postgres]')`; `dialects` narrows (still narrowed by `DB_KIT_TEST_DIALECTS`). A requested Postgres that cannot start fails its suite; it is never skipped.
- `dialectsFromEnv(env = process.env): readonly TestDialect[]`: reads `DB_KIT_TEST_DIALECTS` (`sqlite`, `postgres` or `both`, default `both`); anything else throws `INVALID_OPTIONS` `DB_KIT_TEST_DIALECTS must be sqlite, postgres or both (got "<value>")`.
- `compareSchemas(sqliteHandle, postgresHandle, options: CompareSchemasOptions = {}): Promise<SchemaComparison>`: `{ ok, differences, allowed, report }`; `schema` defaults to `public`; `allow` lists intentional differences.
- `normalizeExpression(text: string): string`: the normalisation applied to index and CHECK expressions before comparison.
- Types: `StartTestPostgresOptions` (`extraFlags`, `locale`, `tls`, `onServerLog`), `TestPostgres`, `TestDatabase`, `TestDialect`, `DialectContext` (`dialect`, `url()`, `open(options?)`), `DescribeEachDialectOptions` (`dialects`, `postgres`), `AllowedDifference` (`kind?`, `table?`, `name?`), `CompareSchemasOptions`, `DifferenceKind` (`table-missing`, `column-missing`, `column-type`, `column-nullability`, `column-default`, `primary-key`, `unique`, `index`, `check`), `SchemaComparison`, `SchemaDifference`.

### `./pooling`

`runtimeDatabaseUrl`, `renderPgBouncer` and the types `PoolRoutingOptions`, `PgBouncerDatabase`, `PgBouncerOptions`, `PgBouncerFiles`, as under `.`.

## Codec manifest

Moving an app from SQLite to Postgres needs each column's *logical* type, because SQLite cannot tell them apart (`0/1` may be a boolean or an integer, TEXT may be a date or a string). The manifest declares them; nothing is inferred.

```ts
const manifest = parseCodecManifest({
  version: 1,
  tables: {
    orders: {
      primaryKey: ['id'],
      columns: {
        id: { codec: 'bigint', nullable: false },
        paid: { codec: 'boolean', nullable: false },
        placed_at: { codec: 'timestamp-epoch-ms', preserveInteger: false, nullable: false },
        meta: { codec: 'json-text', preserveText: false, nullable: true },
        total_cents: { codec: 'integer', nullable: false, generated: true },
      },
    },
  },
});
const codecs = buildCodecs(manifest);
const codec = codecs.column('orders', 'paid');
codec.toPostgres(1); // true        (read SQLite with .safeIntegers(true) so bigint columns stay exact)
codec.toSqlite(true); // 1
codec.canonical(1, 'sqlite') === codec.canonical(true, 'postgres'); // 'true' === 'true'
validateManifest(manifest, { sqlite: introspectSqlite(sqliteDb), postgres: await introspectPostgres(pool) }); // { ok, issues, generated, report }
```

Read Postgres with `pool.query({ text, values, types: POSTGRES_CODEC_TYPES })` on a handle opened with `postgres: { applicationName, codecSession: true }`: timestamp, timestamptz, date and json/jsonb must arrive as raw text (the default parsers round to milliseconds and pre-parse JSON), and `codecSession` pins `TimeZone=UTC` and `DateStyle=ISO, YMD` so that text is deterministic (the parser also accepts second-resolution offsets such as `+00:09:21`). Values are never inferred and never coerced silently.

| codec | SQLite value | Postgres column | notes |
|---|---|---|---|
| `text` | TEXT | `text` | |
| `integer` | INTEGER | `bigint` (`integer`/`smallint` also accepted) | safe JS integer only; beyond 2^53 is a `CODEC_LOSSY` error |
| `bigint` | INTEGER as `bigint` | `bigint` | a bigint end to end, never a JS number; outside int64 is lossy |
| `real` | REAL | `double precision` | NaN and Infinity are refused, and `-0` is refused on the way into SQLite (it stores 0) |
| `decimal-as-string` | TEXT | `numeric` | exact; plain numeric text only (no exponent, NaN, JS number). `acceptSqliteNumeric: true` (opt-in; refused at manifest parse on any other codec) also accepts INTEGER and REAL storage, for a Prisma `Decimal` on a SQLite NUMERIC-affinity column (mixed INTEGER / REAL / TEXT / NULL rows): an INTEGER (number or bigint) becomes its exact decimal string, a REAL the shortest round-trip decimal of the double written out in full (never an exponent: `1e-7` is `0.0000001`); NaN, Infinity and `-0` are refused. A REAL `0.1` and a Postgres `numeric` `0.1` / `0.10` compare equal (decimals are compared with trailing zeros stripped). Converting back writes a SQLite number only when exact (an int64 integer, or a decimal that is the shortest digits of a double) and otherwise refuses with `CODEC_LOSSY` instead of changing the storage class silently |
| `boolean` | exactly `0` or `1` | `boolean` | `2`, `'1'`, `true` are refused |
| `timestamp-iso` | TEXT ISO-8601 with an explicit offset | `text` by default (`preserveText: true`), or `timestamptz` (`preserveText: false`) | sub-microsecond precision and years outside 0001-9999 are lossy; converting back writes UTC `...Z` text |
| `timestamp-epoch-s`, `timestamp-epoch-ms` | INTEGER | `bigint` by default (`preserveInteger: true`), or `timestamptz` (`preserveInteger: false`) | converting back refuses sub-second / sub-millisecond values. `acceptSqliteDatetimeText: true` (needs `preserveInteger: false`; refused at manifest parse otherwise) also accepts TEXT written by SQLite's `datetime()` / `CURRENT_TIMESTAMP`, exactly `YYYY-MM-DD HH:MM:SS[.SSS]` read as UTC, for a column Prisma wrote as integers and raw SQL wrote as text. Anything else (a `T`, an offset, other formats, an impossible date) stays `CODEC_INVALID`. Converting back writes the INTEGER form, so a reverse clone normalises those rows to integers |
| `json-text` | TEXT JSON | `text` by default, or set `pgType: 'text' \| 'json' \| 'jsonb'`. Without `pgType`, `preserveText: true` (default) means `text` and `false` means `jsonb`; giving both with values that disagree is refused at manifest parse | invalid JSON, `NaN` / `Infinity` / `-Infinity` tokens (Python's `json.dumps` emits them) and nesting deeper than 512 levels are refused for every `pgType`. Duplicate object keys: kept verbatim for `text` and `json` (both store the input text exactly and compare it exactly), refused at any depth for `jsonb` (it keeps one key per object) and so in `canonical` of a `jsonb` column; `jsonb` reorders keys, so compare via `canonical` |
| `timestamp-naive` | TEXT exactly `YYYY-MM-DD HH:MM:SS` or `YYYY-MM-DD HH:MM:SS.f` (1-6 fractional digits): SQLAlchemy's SQLite DATETIME storage | `timestamp without time zone` only (no `preserveText`; use `text` to keep the text) | a `T`, an offset, `Z`, an impossible date or non-TEXT storage is `CODEC_INVALID`; years outside 0001-9999 are lossy. `canonical` is `YYYY-MM-DDTHH:MM:SS.ffffff`; converting back writes the 6-digit form, so a reverse clone normalises the 19-char form. Not allowed in a primary key (`primary-key-order-unsupported`) |
| `date-text` | TEXT `YYYY-MM-DD` (a real calendar date) | `date` | anything else is `CODEC_INVALID`; `canonical` is the same `YYYY-MM-DD` |
| `blob` | Buffer | `bytea` | canonical form is the sha256 hex |
| `uuid-text` | TEXT | `uuid` | written back lowercase |

The preserve options default to `true`: an engine move keeps existing contracts as they are, and only an explicit `false` changes the Postgres column type.

A table that must not be copied (an ORM's migration ledger such as `_prisma_migrations`, a derived search table) is still declared, as `{ copy: false, reason: '...' }`: so an UNDECLARED table stays an error, but it is never copied, verified, counted for emptiness or truncated, and is allowed to exist on either side or neither. A foreign key between a skipped table and a copied one is refused (`foreign-key-to-skipped-table`) in both directions. `parseCodecManifest` returns the copied tables in `tables` and the skipped ones in `skipped`.

Every column declares `nullable` (required). NULL into a non-nullable column is a `CodecError` (`CODEC_NULL`) naming `table.column`, as is every invalid (`CODEC_INVALID`) or lossy (`CODEC_LOSSY`) value; the message names the column and the reason, never the value. A column with `generated: true` is verified but excluded from `copyColumns(table)`.

`canonical(value, dialect)` returns a dialect-independent string for exact comparison (timestamps as microsecond UTC ISO, JSON with sorted keys, decimals normalised, blobs as sha256 hex, booleans as `true`/`false`) and `null` for a nullable NULL. A column that **preserves** its stored form (`preserveText: true` / `preserveInteger: true`, the default) compares the exact stored text or integer: `2026-01-01T00:00:00Z` and `2026-01-01T00:00:00.000Z`, or `{"a":1}` and `{ "a": 1 }`, are different values there, and equal only when the codec actually converts. JSON numbers are compared as exact decimals (`1`, `1.0`, `1e0` and `10e-1` are equal; integers past 2^53 stay distinct) and strings byte-exact after escape normalisation.

`validateManifest` fails on: an undeclared table or column (named, with the side it was found on), a declared table or column missing from either side, a `generated` flag that does not match each engine, and a codec whose expected Postgres type is not the real column type. `ok` is true only with zero issues; `report` is the human-readable form.

## Clone (`@andrewpopov/db-kit/clone`, `db-kit clone --plan-only | --dry-run | --execute`)

SQLite to Postgres clone. `--plan-only` does everything that happens **before** anything is written; `--execute` runs the plan in one Postgres transaction and commits an exactly verified copy or leaves the target logically unchanged; `--dry-run` does all of it, verification included, then ROLLBACK (not free: it writes WAL and leaves dead tuples). The target schema comes from the app's own Postgres migrations; clone never creates it (its only DDL is the temporary foreign-key drop/re-add and the `db_kit` receipt table).

```
DB_KIT_TARGET_URL=postgres://... db-kit clone --from-live /srv/app/data/app.db --manifest manifest.json \
  --writers-stopped (--plan-only | --dry-run | --execute) [--topology cluster.json] [--confirm-production host:port/db] [--truncate] [--json] [--commit-poll-seconds 30]
```

- **Target URL only from the environment** (`DB_KIT_TARGET_URL`), never argv. Exit codes: `0` plan has no refusals / dry run verified / COMMITTED, `1` refused or failed with the target unchanged, `2` usage error, `4` COMMIT ABORTED (nothing committed), `5` COMMIT outcome UNKNOWN (inspect `db_kit.clone_receipt` and the target before doing anything; never re-run blindly).
- **Snapshot** (`takeSnapshot({ livePath, writersStopped })`): refuses without `writersStopped: true` (operator attestation that every writer is stopped). With writers stopped it first runs `PRAGMA wal_checkpoint(TRUNCATE)` on the live database (a WAL database's `-wal` usually still exists at cutover) and refuses with `live-checkpoint-blocked` if the checkpoint is busy or the `-wal` is not empty afterwards (someone still holds it). It then takes the write lock (`BEGIN IMMEDIATE`) and holds it until the after-evidence is read, so a writer that was not stopped is refused (`live-writer-active`) in either journal mode while readers, db-backup included, are unaffected. It then takes the copy with `@andrewpopov/db-backup`'s `createSqliteSnapshot` into a private `0700` temp directory, records the copy's sha256, and refuses if the live main file's size, mtime or sha256, or the `-wal` size, differ before and after the copy (`-shm` is ignored: every reader touches it). The copy must pass `PRAGMA integrity_check`, `foreign_key_check` and be UTF-8. The directory is removed on every exit path.
- **Target identity**: one `pg.Client`, one `READ ONLY` transaction, `search_path = ''`, catalog reads from `pg_catalog`. Prints `system_identifier`, database, address and version; refuses a standby (`pg_is_in_recovery()`). A target is non-production only when host, port, `system_identifier` and database ALL match a `"production": false` entry of the `--topology` JSON (an array of `{host, port, systemIdentifier, database, production}`, or `{"entries": [...]}`); otherwise `--confirm-production` must equal `host:port/database`. No topology means production.
- **Schema gate** beyond `validateManifest`: real primary keys equal the manifest's; NOT NULL agrees with `nullable`; refuses non-internal triggers (any enable mode), rules, row level security, partitioned or inherited tables, NOT VALID foreign keys, comments on a foreign key, any event trigger in the database, a publication covering a copied table, any subscription, a sequence that is unowned, shared between columns, or cycling (including a CHECK constraint, index expression, generated column or column-type domain that calls a volatile function such as `nextval` (`volatile-expression`: it would advance the sequence during COPY and survive a rollback), a late-bound `nextval('x'::text)` default anywhere in the database, which has no dependency to follow: `sequence-dynamic-default`), a publication that is FOR ALL TABLES or covers schema `db_kit` (it would adopt the receipt table), NOT VALID foreign keys into a copied table from uncopied tables, and (with `--truncate`) a foreign key into a copied table from a table that is not copied. A foreign table is not a base table, so a manifest that declares one fails `validateManifest`.
- **Capabilities and state**: ownership of every copied table, `CREATE` for schema `db_kit` (the receipt schema, outside manifest coverage; an existing `db_kit.clone_receipt` must have the exact expected columns and primary key and no RLS, triggers, rules or publication membership), non-empty copied tables (refused unless `--truncate`), a WAL archiver failure in the last 15 minutes, a replication slot retaining more than 5 GiB.
- **Source data**: TEXT containing NUL in a copied non-blob column is refused naming `table.column`.
- **Source limits** (computed on the snapshot, in the plan and again under the locks, so they refuse before any load instead of failing mid-COPY): `varchar-overflow` when a value is longer, in characters, than the target's `character varying(n)` / `character(n)` (names `table.column`, `n`, the count of rows over and the longest length seen); `integer-width` when a column with the `integer` or `bigint` codec holds a value outside the target's `smallint` / `integer` / `bigint` range, counting exactly what the codec accepts: INTEGER values and TEXT that is a plain decimal integer (SQLite INTEGER is 64-bit, SQLAlchemy `Integer` is `int4`; a REAL fails codec validation instead; names `table.column`, the type and the offending min or max); `orphan-foreign-keys` when a child row of a target foreign key between copied tables has no parent row (MATCH SIMPLE: a row with any NULL key column is not checked; names the constraint, child, parent and row count). The orphan scan runs only where SQLite equality is Postgres equality: `integer`/`bigint` codecs on both sides with every key value INTEGER-stored, or `text` codecs on both sides with every value TEXT-stored (compared `COLLATE BINARY`, so `NOCASE`/`RTRIM` columns cannot hide an orphan). Any other key (timestamps, UUIDs, mixed codecs, TEXT in an integer column) is listed in the plan as `orphan-check-skipped` (`skippedChecks` in `--json`; informational, never a refusal): the re-`ADD CONSTRAINT` before COMMIT still refuses a real orphan. The scan is a `LEFT JOIN`, so SQLite indexes the parent key itself and the cost is linear even when the parent key has no index (1M children / 1M parents on an unindexed parent key: 0.21 s; the earlier correlated `NOT EXISTS` took 3.1 s at 20k and 12.2 s at 40k, quadratic, about 2 h extrapolated to 1M, under `ACCESS EXCLUSIVE` locks). Values are never printed. A MATCH FULL key is checked as MATCH SIMPLE, so a partly-NULL row still fails at the re-`ADD CONSTRAINT`.
- **Plan output**: target identity, per-table rows and estimated bytes, the foreign keys that will be dropped and re-added (with `confrelid`, `conkey`, `confkey`, `conpfeqop`, `confupdtype`, `confdeltype`, `confmatchtype`, `confdelsetcols`, deferrable/deferred, validated, the referenced index), incoming references from uncopied tables, each sequence with its computed `RESTART WITH` (extreme in the sequence's direction, plus `sqlite_sequence` for AUTOINCREMENT, plus the increment; refused when outside min/max; `null` for an empty table), and every refusal.
- **Errors** are an allowlisted code plus table/column/object identity (`CLONE_REFUSAL_CODES`), never a driver message, value, SQL or URL.

### Execution

One `pg.Client`, one transaction (`lock_timeout` 10 s, `statement_timeout` 0, `search_path` empty, `row_security` off). The order is: verified snapshot; `LOCK TABLE ... ACCESS EXCLUSIVE` on every copied and FK-related table in name order; the **whole preflight again under the locks** (authoritative; any refusal aborts); `TRUNCATE ... RESTRICT` over the copied set if `--truncate` and something is there; `DROP CONSTRAINT` for the foreign keys of copied tables; `COPY ... FROM STDIN` per table in manifest order; re-`ADD CONSTRAINT` with the identical definition (Postgres re-validates) and a field-by-field comparison with the captured catalog rows (`foreign-keys-changed` on any difference); `ALTER SEQUENCE ... RESTART [WITH n]`; verification; the receipt; COMMIT. Nothing here uses `session_replication_role`, `nextval` or `setval`.

- **Load**: SQLite TEXT is read as its stored bytes and refused if it is not valid UTF-8 (`source-invalid-utf8`; checked in the plan, again at load and at verify, since a lossy decode would verify against itself). SQLite is read with 64-bit integers as `bigint`, ordered by primary key (`COLLATE BINARY` on text keys, uuid text lowercased, never the column's declared collation), converted by each column's codec and streamed as COPY text (backslash, tab, newline, CR escaped; `\N` for NULL; bytea as `\\x` hex; generated columns omitted). Memory is one ~1 MiB chunk plus the stream's buffer, never a table; backpressure is honoured.
- **Verification**: every declared column (generated ones too) of every table is compared row by row, in primary-key order, between a second independent read of the snapshot and the target read through a server-side cursor (5000 rows per fetch; `COLLATE "C"` on text keys). Rows are compared as a versioned, type-tagged, length-prefixed encoding of the codecs' canonical forms; the per-table SHA-256 over those encodings is the receipt. The first difference refuses naming table and column, never a value. A primary key whose order differs between the SQLite text and the converted Postgres type (`decimal-as-string`, converting `timestamp-iso` or `json-text`) is refused up front (`primary-key-order-unsupported`).
- **Receipt and COMMIT outcome**: `db_kit.clone_receipt(run_id uuid primary key, started_at timestamptz, manifest_sha text, per_table jsonb)` gets one row before COMMIT, and `txid_current()` is recorded. No COMMIT error is proof of anything (a pooler can give up after the server committed), so the transaction's own `txid_status` decides: asked on the same connection first, then, if that is gone, clone reconnects, re-checks `system_identifier` and database, and polls `txid_status` (bounded by `--commit-poll-seconds`; "in progress" keeps waiting). It reports COMMITTED (the result says `acknowledged: false`), ABORTED or UNKNOWN, and never retries the COMMIT. The receipt row is evidence, not the barrier. The receipt table is locked with the copied tables and re-validated (no trigger, rule, RLS or publication) before the insert. If removing the temporary snapshot fails after the outcome is known, the outcome is kept and reported with `cleanupWarning` / `cleanupFailed` and a stderr warning.
- **Progress and timing**: one line per table and phase on stderr (suppressed with `--json`); the result carries per-table rows, load/verify seconds, rows/s and the digests. `scripts/clone-perf.mjs` generates a fidash-shaped synthetic SQLite of N GB and times plan, load, verify and commit against a throwaway target (`DB_KIT_TARGET_URL=... node scripts/clone-perf.mjs --gb 1 --reset`). Measured locally (M-series Mac, embedded Postgres 17, 0.9 GB file, 3.1 M rows): load 328 k rows/s (96 MB/s), verify 116 k rows/s, 45 s end to end, peak RSS 521 MB (463 MB at a tenth of the size).

## Testing on both dialects (`@andrewpopov/db-kit/testing`)

A subpath, never loaded by the root entry. It needs two OPTIONAL peers the app installs as **devDependencies**: `embedded-postgres` (a real throwaway Postgres; it never enters the production dependency tree) and `vitest` (only for `describeEachDialect`; `startTestPostgres`, `createTestDatabase` and `compareSchemas` work under any runner). If `embedded-postgres` is missing, `startTestPostgres` throws a `DbKitError` that says to `npm i -D embedded-postgres`.

```ts
import { describeEachDialect, compareSchemas, startTestPostgres, createTestDatabase } from '@andrewpopov/db-kit/testing';

describeEachDialect('orders repository', ({ dialect, url, open }) => {
  it('saves and reads an order', async () => {
    const handle = open();            // a db-kit handle on a fresh SQLite file / a fresh Postgres database
    await migrate(handle);            // your app's own migration, per dialect
    // ... url() is the database's URL if you need it
  });
});
```

- `startTestPostgres({ extraFlags?, locale?, tls?, onServerLog? })` returns `{ url, config, caPem, startupMs, stop() }`: a real Postgres in a temp directory on a random free port with password auth (no TLS unless `tls: { san? }`, which needs `openssl`). A startup failure throws `DbKitError` `TEST_POSTGRES_START_FAILED` carrying postgres's own log, and a port collision is retried on a fresh port. `locale` is `'C'`, a libc locale name, `'icu:en-US'` (a server built with ICU) or `'builtin:C.UTF-8'` (the PG 17 builtin provider production uses; an explicit option, the default stays the host's initdb default). `onServerLog(line, stream)` is called for every non-empty server log line (`stream` is `'stdout'` or `'stderr'`) for the cluster's whole lifetime, including start attempts; a throwing listener is ignored, e.g. `startTestPostgres({ onServerLog: (line, stream) => appendFileSync('pg.log', `${stream} ${line}\n`) })`. `createTestDatabase(server)` makes a fresh `test_<random>` database and returns `{ name, url, config, release() }`; `release()` drops it (open connections are terminated).
- **Process exit.** `embedded-postgres` hooks the process at import (`async-exit-hook`), and its `beforeExit` hook calls `process.exit(0)`, which overrides a test runner's `process.exitCode = 1`: a failing run (for example a vitest `globalSetup` that starts a server) reported success. `startTestPostgres` removes exactly the listeners that import added (`exit`, `beforeExit`, SIGHUP/SIGINT/SIGTERM/SIGBREAK, `message`), right after the import, and does its own cleanup instead: an unstopped server is stopped and its directory removed on `exit`, and on SIGHUP/SIGINT/SIGTERM (then the signal is re-raised, so the process still dies by that signal, unless you have your own listener for it). It never touches `process.exitCode`, and the server child is unref'd so a forgotten `stop()` cannot hold the process open. If your own code imports `embedded-postgres` before db-kit does, that import's listeners are yours to remove.
- `describeEachDialect(name, fn, opts?)` runs `fn({ dialect, url, open })` inside `describe('<name> [sqlite]')` and `describe('<name> [postgres]')`: a throwaway SQLite file, and a fresh database on one Postgres server shared by the whole test file (stopped after the file). `url()` and `open()` are functions to call inside tests (`fn` itself runs at collection time); handles from `open()` are closed afterwards. `DB_KIT_TEST_DIALECTS=sqlite|postgres|both` (default both) narrows a run, and a mistyped value throws. **If Postgres is requested and cannot start, its suite fails; it is never skipped.** (vitest lists the tests of a suite whose `beforeAll` threw as skipped under a FAILED suite, and the run exits non-zero.)
- `compareSchemas(sqliteHandle, pgHandle, { allow?, schema? })` returns `{ ok, differences, allowed, report }`: the schema your migration produced on each side, compared on tables, columns (logical type class, nullability, default presence), primary keys, unique constraints, indexes (partial `WHERE` and expression indexes included) and CHECK constraints. A unique index of plain columns counts as a unique constraint. Index and check expressions are compared after normalising case, quoting, whitespace, parentheses and Postgres casts; names only label a difference. Record intentional differences in `allow` (`{ kind?, table?, name? }`, each given field must match), for example a column that is `boolean` on Postgres and `integer` on SQLite: `{ kind: 'column-type', table: 'users', name: 'active' }`. A dropped partial index on either side fails by name.

Where `embedded-postgres` has actually run (the spike): macOS arm64 with Node 24.14 (local development; first start of a fresh install took 53 s on a busy machine, later starts about 3 to 4 s), `skybox` (linux/x64, Node 24.16, a start takes about 2 s; the full suite including its real-Postgres tests passes there) and `wintop` (the same suite passed there on earlier lane runs, as their `lane: running on wintop` lines show; its platform and architecture were not recorded). Linux aarch64 (bigpi) has NOT been tested with embedded-postgres: the clone throughput harness was only run locally.

### Reverse clone: Postgres to SQLite (the rollback window)

`db-kit clone --reverse --to-sqlite <new path> --sqlite-template <file> --manifest <file> --writers-stopped [--dry-run] [--topology f] [--confirm-production host:port/db] [--json]`, or `reverseClone(options)` from `@andrewpopov/db-kit/clone`. Stop and drain every writer first (`--writers-stopped` is your attestation), then flip `DATABASE_URL` yourself afterwards. The source URL comes from `DB_KIT_SOURCE_URL` only. Exit codes: `0` written (or dry run verified), `1` refused (nothing at the target path), `2` usage, `3` PUBLISHED WITH WARNINGS: the SQLite file is in place and verified, but a later step failed (`warnings`: `temp-not-removed`, `directory-fsync-failed`, `receipt-not-written`). Never treat 3 as "target unchanged".

- **Skipped tables and foreign keys**: a Postgres foreign key from a `copy: false` table to a copied one is allowed (the target's skipped tables keep the template's content, and the post-load `foreign_key_check` still refuses a violation); a copied table referencing a skipped one is refused as `foreign-key-to-skipped-table`.
- **The target is a NEW file** that must not exist (a dangling symlink counts); neither may its `-journal`, `-wal`, `-shm` (a hot journal would be replayed over the verified file) or `.receipt.json`, checked before the load and again just before publishing (`sqlite-target-exists`, with the suffix as the object). Its schema is your app's own SQLite migrations, supplied as an already-migrated EMPTY **template** file that is copied (SQLite's backup API, so a WAL template is fine) and never modified or created by clone; a template with rows in a copied table, a damaged one, or one that does not match the manifest is refused. A template's journal mode is kept. Tables declared `copy: false` keep whatever the template holds, such as its own migration ledger.
- **Source**: one `pg.Client` in `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY` with `row_security` off, a pinned session (UTC, ISO dates, `bytea_output=hex`, `extra_float_digits=3`, both as startup options and again with `SET LOCAL`, since a role or database default of `escape` or `0` would otherwise change what both sides of a verification read) and fixed type parsers (the bytea parser rejects anything but hex); identity and production confirmation as for the forward clone; a standby is refused (`source-in-recovery`).
- **Load** into a hidden temp file in the target's directory, in one SQLite transaction with `foreign_keys` off: each value through the codec's `toSqlite` (lossy values refuse by `table.column`: `-0`, a timestamp finer than the epoch unit, values outside SQLite's ranges), generated columns omitted. Then `PRAGMA foreign_key_check` must be empty (`sqlite-foreign-key-violation`) and `integrity_check` ok (`sqlite-integrity-failed`) before COMMIT. For an AUTOINCREMENT table whose integer key owns an ascending Postgres sequence, `sqlite_sequence` becomes the highest id that sequence ever issued (never below the rows present), so ids are not reused.
- **Verify** every table row by row against a second read of the same Postgres snapshot, in the same key order (Postgres `COLLATE "C"`, SQLite `COLLATE BINARY`), on the same canonical encoding as the forward clone.
- **Only then**: fsync, a no-clobber hard-link of the temp file into place (a file that appeared meanwhile is never overwritten), fsync of the directory, and `<path>.receipt.json`, itself linked without clobbering (run id, source identity, manifest hash, the file's sha256, per-table counts and digests). The database file is the commit point. Numeric options (`fetchRows`, `batchBytes`, `lockTimeoutMs`, `commitPollMs`, `maxSlotRetentionBytes`, `--commit-poll-seconds`) are validated up front and refused as `invalid-option` naming the option (`fetchRows: 0` would otherwise "verify" empty tables). A killed process leaves no file at the target path, only a hidden `.<name>.db-kit-tmp-*` file you can delete.

#### Export for an app: `exportToSqlite` / `runExportSqliteCli`

The swap-back path every app shares, from `@andrewpopov/db-kit/clone`. The app supplies a `SqliteExportApp`: its forward `manifest`, optional `skipTables` (name to reason, such as its migration ledger), `buildTemplate(path)` (write an EMPTY file with the app's own SQLite schema), `ledger: { query, expected }` (SQL returning an `id` column on Postgres, and the ids the code defines) and an optional `smoke(copyPath)`.

db-kit does the rest, in order: refuse unless `writersStopped` (`writers-not-stopped`, before anything is built); build the template in a `db-kit-export-*` temp directory and delete any rows a migration seeded into a copied table (`templateRowsCleared`; skipped tables keep theirs); compare the Postgres ledger with `expected()` and refuse on any difference (`ledger-mismatch`, message names the ids missing from Postgres and unknown to the code); run `reverseClone`; then call `smoke` on a COPY of the published file. A throwing smoke is the warning `smoke-open-failed: <message>`, never a refusal. The temp directory is always removed.

`runExportSqliteCli(argv, io, env, app, { sourceUrlEnv, tlsCaFileEnv })` (`sourceUrlEnv` default `DATABASE_URL`; `tlsCaFileEnv` optional, see below) runs `export-sqlite <out.db> [--writers-stopped] [--dry-run] [--confirm-production host:port/db] [--env-file <path>]` and `sqlite-template <path>` (refuses an existing path, ignores `--env-file`). Success is one JSON line on `io.out`: `{ ok, command, outcome, path, receiptPath, tables, rows, sequences, warnings, templateRowsCleared }`. A refusal or error is one JSON line on `io.err`: `{ ok: false, command, error, refusal? }`, with the URL and password scrubbed. The URL may carry Prisma client params: `connection_limit`, `pool_timeout`, `connect_timeout`, `socket_timeout`, `statement_cache_size`, `pgbouncer` and `schema=public` are dropped before parsing (`exportSourceUrl`); any other `schema` is refused, and any other unknown param still refuses as `source-url-invalid`. Exit codes: `0` written or dry run verified, `1` refused or failed, `2` usage, `3` file in place but `warnings` is non-empty.

**Prisma apps** (`@andrewpopov/db-kit/prisma`, no Prisma dependency added to db-kit): `prismaExportApp({ manifest, sqliteSchemaPath, postgresMigrationsDir, prismaBin?, databaseUrlEnv?, skipTables?, smoke? })` builds the template with `prisma migrate deploy` against the SQLite schema (`file:<path>` through `databaseUrlEnv`, default `DATABASE_URL`) and compares `_prisma_migrations` (finished, not rolled back) with the migration directories under `postgresMigrationsDir`. `_prisma_migrations` is skipped by default.

```ts
import { runExportSqliteCli } from '@andrewpopov/db-kit/clone';
import { prismaExportApp } from '@andrewpopov/db-kit/prisma';
import { manifest } from './manifest.js';

const app = prismaExportApp({ manifest, sqliteSchemaPath: 'prisma/schema.prisma', postgresMigrationsDir: 'prisma/postgres/migrations' });
process.exitCode = await runExportSqliteCli(process.argv.slice(2), { out: console.log, err: console.error }, process.env, app);
```

**Drizzle apps** (`@andrewpopov/db-kit/drizzle`): `drizzleExportApp({ manifest, sqliteMigrationsFolder, postgresMigrationsFolder, migrationsTable?, migrationsSchema? })` applies the SQLite migrations with Drizzle's own migrator and compares the Postgres ledger's `created_at` with the `when` of every entry in the Postgres `meta/_journal.json`. The ledger table (default `__drizzle_migrations`, schema `drizzle`) is skipped by default.

```ts
import { runExportSqliteCli } from '@andrewpopov/db-kit/clone';
import { drizzleExportApp } from '@andrewpopov/db-kit/drizzle';
import { manifest } from './manifest.js';

const app = drizzleExportApp({ manifest, sqliteMigrationsFolder: 'drizzle/sqlite', postgresMigrationsFolder: 'drizzle/pg' });
process.exitCode = await runExportSqliteCli(process.argv.slice(2), { out: console.log, err: console.error }, process.env, app);
```

**Pass the app's production env file with `--env-file <path>`** instead of exporting `DATABASE_URL` yourself. It is parsed like an app's dotenv loader (Node's `util.parseEnv`), takes the variable named by `sourceUrlEnv` from the file, wins over the environment, and never writes to `process.env`. Do not `set -a; . .env`: production lines are unquoted and a URL like `...?sslmode=disable&connection_limit=5` has its `&` read by the shell as "run in the background", leaving `DATABASE_URL` empty (`source-url-missing`). An unreadable file, or one without the variable, refuses `source-url-missing` naming the path.

**Private CA (`tlsCaFileEnv`).** Name an env var that holds the path of a PEM CA file and the CLI reads the file and passes it as `tlsCa`, so `sslmode=verify-ca`/`verify-full` verifies against that CA instead of Node's public trust store. The variable is read from the same place as the URL (`--env-file` when given, and then only the file: a file that lacks the variable or sets it empty means unset even if the environment has it; else the environment). A value that is not a single-line path, a path that cannot be read, or a file with no certificate Node's `X509Certificate` can parse, refuses `tls-ca-unreadable` (the message names the variable, and the path only when the value is a path, never the contents). A `verify-ca`/`verify-full` URL with the variable unset or empty refuses `tls-ca-missing`. Without `tlsCaFileEnv` the CLI behaves exactly as before.

Swap procedure: stop and drain every writer; export to a path outside the live location; move the old SQLite file (and its `-wal`/`-shm`) aside and put the export in place; point the app at SQLite; restart it and check health.

## URL forms

**SQLite**, `file:` and `sqlite:` are equivalent:

| URL | Meaning |
|---|---|
| `file:app.db`, `file:./app.db` | relative to the process cwd at open time |
| `file:/abs/app.db`, `file:///abs/app.db` | absolute |
| `file::memory:` | private in-memory database |

No query string, fragment or authority (`file://host/x` is refused). Paths are percent-decoded.

**Postgres**, `postgres:` and `postgresql:`:
`postgres://[user[:password]@]host[:port]/database[?sslmode=...]`. Port defaults to 5432. Percent-encode special characters in user and password. Accepted query keys: `sslmode`, `user`, `password` (a password may be given in the userinfo or as `?password=`, not both). Anything else is an error.

Any other scheme is rejected.

## Defaults

SQLite (each applied and **read back**; a mismatch throws `SQLITE_PRAGMA_UNVERIFIED`): `journal_mode=WAL` (in-memory databases are exempt; `readonly: true` does not request it), `busy_timeout=5000` (`busyTimeoutMs`), `foreign_keys=ON`, `synchronous=NORMAL`.

Postgres (`PostgresOptions`): `applicationName` (**required**, appears in `pg_stat_activity`), `statementTimeoutMs=30000` (server-side, per connection, sent as a startup option; 0 disables and overrides any role/database default), `poolSize=10`, `idleTimeoutMs=30000`, `connectionTimeoutMs=10000`, `healthTimeoutMs=5000` (bounds the whole `select 1`; `health()` uses its own short-lived connection, destroyed on timeout, so a stuck probe never holds a pool slot), `tlsCa` (PEM, for a private CA), `onPoolError`.

### sslmode (default `disable`)

| mode | TLS | certificate chain | hostname |
|---|---|---|---|
| `disable` | no | n/a | n/a |
| `require` | yes | not verified | not verified |
| `verify-ca` | yes | verified | not checked |
| `verify-full` | yes | verified | **verified** |

Use `verify-full` for anything off the machine. `require` only encrypts; it does not stop an active attacker.

## Redaction guarantee

The password is never in: `describe()` output, any `DbKitError` message, or an error produced by a connect failure (wrong password, unreachable host), including its `cause` chain and `String(err)`. Parse errors never quote the URL. Postgres driver errors surfaced by `health()` and `close()` are re-created with the password removed; the original is deliberately not attached as `cause`. Errors thrown by calling `handle.pool` directly are the driver's own: they carry no password today (the driver never echoes it), but that is the driver's behaviour, not this kit's. `describe()` still shows the user name and host.

## Tests

Run `npm run hooks` once after cloning to enable the pre-push gate.

`npm test` starts a real throwaway Postgres (`embedded-postgres`, temp dir, random port, password auth, self-signed TLS) so both dialects are always exercised; nothing is skipped. First run downloads the platform binary through npm.

## Shared PgBouncer defaults

`db-kit` owns reusable pool configuration and connection routing. Deployment
adapters own installing PgBouncer, service accounts, file ownership, reloads and
per-cluster capacity assignments. No host inventory or credentials belong in this
package. Install PgBouncer 1.26 or later and verify its startup-parameter behavior
before routing traffic.

New application runtimes should use the shared entrypoint:

```ts
import { openDatabaseFromEnvironment } from '@andrewpopov/db-kit';
const database = openDatabaseFromEnvironment(process.env, {
  postgres: { applicationName: 'example-api' },
});
```

For PostgreSQL this requires `POOLED_DATABASE_URL`, preserving the database, user
and password from `DATABASE_URL`. Missing pooling fails explicitly. SQLite stays
direct. Existing `openDatabase(url)` remains an explicit URL API for compatibility;
existing consumers do not switch until their adapter adopts the new entrypoint.
For Prisma or other runtimes, use the ORM-independent
`runtimeDatabaseUrl(env, options)` from `@andrewpopov/db-kit/pooling`.

`purpose: 'migration' | 'backup' | 'session'` selects the original direct URL.
Use dedicated connections for LISTEN, session advisory locks, SQL PREPARE and
other long-lived session-affine operations. Session pooling is the compatibility
default. An operator may explicitly choose transaction pooling for a database
only after verifying its drivers and query patterns. `pooling:
'preferred'` explicitly permits direct fallback, and `'off'` explicitly opts out.
Do not replace `DATABASE_URL` globally: migration and backup tools still need it.

The generic CLI reads URLs only from environment variables named in a manifest:

```json
{
  "serverConnectionBudget": 14,
  "databases": [
    { "name": "example", "urlEnv": "EXAMPLE_DATABASE_URL" }
  ]
}
```

```sh
db-kit pool plan --config pool.json
db-kit pool render --config pool.json --output-dir /private/new-pool-config
```

Plan prints counts and budget only. Render creates a new POSIX directory with
mode 0700 and writes `pgbouncer.ini`, `users.txt` and `runtime.json` with mode
0600; it refuses an existing directory. These files contain credentials: keep
them out of git and logs. Windows hosts should use WSL or a POSIX deployment
adapter to render private files. The rendered config references the installed
`authFile` (default `/etc/db-kit-pool/users.txt`) and `socketDirectory` (default
`/run/db-kit-pool`); adapters must install the files and create the socket directory
for their unprivileged PgBouncer account before starting the service.

The renderer uses loopback, session pooling, five normal plus two reserve
connections per database, a hard cap per database, and prepared-statement support.
The sum of caps must fit the explicit server budget. Names match upstream database
names, so aliases cannot multiply their allowance. Credential conflicts fail.
Upstream TLS is retained; different TLS modes require separate instances, and
verified TLS requires `serverTlsCaFile`. Driver-specific URL options supported
by the renderer are retained on the runtime URL; unsupported options fail rather
than being silently dropped. Nonstandard driver schemes need a consumer adapter.

`statement_timeout`, `bytea_output` and `extra_float_digits` are accepted startup
parameters. They are never added to `ignore_startup_parameters`. PostgreSQL does
not report all of these settings to PgBouncer; listing them in
`track_extra_parameters` does not make transaction pooling isolate them. Use
session pooling with db-kit's `openPostgres`/`openDatabaseFromEnvironment` startup
contract. Session pools keep one server per connected client; size client pools
and worker counts to fit the assigned server cap. Check prepared queries,
transactions, timeout isolation and codec settings through the deployed pool
before activating runtime routing. Do not switch all drivers to transaction
pooling merely because basic queries succeed.

The pure `renderPgBouncer(options)` API returns the same artifacts for typed
deployment adapters. It performs no shell execution or service mutation.

From a db-kit source checkout, run `npm run verify:pool` with a canonical
`POOLED_DATABASE_URL` and two free server slots to check the installed pool
read-only. This explicit integration probe is separate from the embedded-PostgreSQL
unit suite. It verifies prepared queries, transactions, startup settings, timeout
isolation and health without logging the URL or driver errors.
