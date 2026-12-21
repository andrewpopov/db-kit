---
kind: architecture
summary: "The numbered rules an implementer must not break in db-kit: secrecy, verified settings, codecs, clone safety, pooling, subpath boundaries, each with its guard"
---
# Kit rules

A guard is a test file and the exact title of the test that fails when the rule breaks. Usage, defaults and errors are in the root `README.md`.

1. **The password never reaches a message.** Parse errors are built from structural facts (scheme, field names), never the URL. Driver errors are re-created by `scrubError`, and the original is not kept as `cause`. `describe()` prints `***`. Never interpolate a URL or `config.password` into an error.
   Guard: `src/url.test.ts` "a key equal to the password is not in the message"
   Guard: `src/errors.test.ts` "removes every occurrence of each secret from message and code, and drops the original cause chain"

2. **Settings are verified, not assumed.** Each SQLite pragma is read back after it is set; a mismatch closes the handle and throws `SQLITE_PRAGMA_UNVERIFIED`. Postgres `statement_timeout` is a per-connection startup option, so `0` really disables it.
   Guard: `src/sqlite.test.ts` "applies fleet pragmas that read back on the live connection"
   Guard: `src/postgres.test.ts` "statementTimeoutMs: 0 really disables, overriding a role-level default, on every pooled connection"
   No guard for the `SQLITE_PRAGMA_UNVERIFIED` throw itself.

3. **A Postgres connection must name itself.** `applicationName` has no default, so an operator can find the connection in `pg_stat_activity`.
   Guard: `src/postgres.test.ts` "requires applicationName"

4. **`sslmode` defaults to `disable`; only `verify-full` checks the hostname.** Remote databases must ask for `require`, `verify-ca` or `verify-full`.
   Guard: `src/postgres.test.ts` "tls: require encrypts without verifying; verify-ca checks the chain only; verify-full also checks the hostname"

5. **Codecs never infer and never echo a value.** A column's logical type is declared. A `CodecError` names `table.column` and the reason, because a value may be personal data.
   Guard: `src/codecs/codecs.test.ts` "uuid, blob and text refuse the wrong shape; error messages never contain the value"

6. **A clone refusal is an allowlisted code plus an identity.** No driver message, SQL, value or URL leaves clone.
   Guard: `src/clone/cli.test.ts` "maps an unexpected driver failure to preflight-failed without its message"

7. **Clone reads a live SQLite file only after the operator attests every writer is stopped.**
   Guard: `src/clone/snapshot.test.ts` "refuses without writersStopped: true, before reading anything"

8. **A target is production unless the topology says otherwise on every identifying field.** No topology, a partial match, or a conflicting `production: true` entry mean production.
   Guard: `src/clone/plan.test.ts` "is non-production only when every field matches a production:false entry"
   Guard: `src/clone/plan.test.ts` "stays production when one entry says production:false and another matching entry says true"

9. **Reverse clone never overwrites.** The target file, its journal files and its receipt must not exist before the load or just before publishing.
   Guard: `src/clone/reverse.test.ts` "a file appearing at the target path while the clone runs is never overwritten"
   Guard: `src/clone/reverse.test.ts` "never replaces an existing receipt file: refused up front, and again just before publishing"

10. **A pooled runtime URL must keep the direct database, credentials and schema.**
    Guard: `src/pooling.test.ts` "refuses a pool that changes database identity or credentials without leaking either URL"

11. **Optional peers load only from their own subpath.** `drizzle-orm` stays an optional peer and the root never imports it; the testing API (`embedded-postgres`, `vitest`) is not on the root.
    Guard: `src/exports.test.ts` "root entry exports the documented API and does not pull in drizzle"
    Guard: `src/exports.test.ts` "exports the documented testing API on its own subpath, not on the root"

12. **A requested test dialect is never skipped.** If Postgres is requested and cannot start, its suite fails.
    Guard: `src/testing/testing.test.ts` "both requested: the sqlite test passes and the postgres test FAILS by name"

13. **Every export is a compatibility commitment.** Add a `.changes/unreleased/` fragment for any user-visible change; never hand-edit `CHANGELOG.md`.
    No guard

## How we got here

- 2026-12-20: rules written down from the old rulebook "Design decisions" and the tests (BRAIN-5105).
