# AGENTS.md

## Environment variables

Every env var the code reads — via `server/src/env.ts`'s `Env` interface or a direct `process.env` lookup anywhere under `server/src/` — must be added to the environment variables table in `README.md` (Name / Required / Description / Example) in the same change. Prefer reading through `server/src/env.ts` (the `Env` interface, or a standalone helper like `requireDatabaseUrl` for scripts that shouldn't need the full `Env`) over a bare `process.env` lookup. A direct `process.env` read is only acceptable when it's genuinely outside the app's own `Env` schema — e.g. `TEST_DATABASE_URL` in `server/src/test/db.ts` (configures the test harness, not the running server) or `NODE_ENV` in `server/src/bootstrap.ts` — and it is still in scope for the README table: the table is the single source of truth for what the deployment or test setup must configure, independent of which code path reads it. Exception: env vars whose literal names never appear in this repo's own code — e.g. the Sentry/OTel exporter vars `server/src/bootstrap.ts` reaches by forwarding `process.env` wholesale to `@fohte/service-kit/observability` — belong to that package's contract, not this one; document the pass-through, not names owned elsewhere.

## Code organization rules

### Split files before they grow past ~500 lines of production code

When a change would push a file's non-test code past ~500 lines, split it along responsibility seams before adding more. Keep external import paths unchanged by keeping the entrypoint file in place and re-exporting the pieces you split out into new files (e.g. `index.ts` re-exports from the new files). Tests move together with the code they verify.

Prefer creating a new focused file over appending to the largest existing one.

### テストや story のためだけに export しない

テストや story は、production のコードと同じ公開 API を通して対象を使う。内部の関数・定数・型をテストのためだけに export しない。単体でテストしたいロジックは別モジュールに切り出して production もそこから import し、story で描画する View は container とは別のファイルに置く。

`knip --production` がこの違反を検出する。指摘を `@internal` / `@public` タグや knip の `ignore` 系の設定で隠さない。

## Error handling rules

### Return a `Result` instead of throwing

`errorHandling` in `eslint.config.js` bans `throw`/`try-catch` in production code and requires every returned `Result` to be consumed (`no-restricted-syntax`, `neverthrow/must-use-result` in `@fohte/eslint-config`). Return a `Result`/`ResultAsync` from [neverthrow](https://github.com/supermacro/neverthrow) instead (add it as a dependency first if this package doesn't have it yet):

```ts
// bad: throws
function parseConfig(raw: string): Config {
  if (!isValid(raw)) throw new Error('invalid config')
  return JSON.parse(raw)
}

// good: returns a Result
function parseConfig(raw: string): Result<Config, ConfigError> {
  if (!isValid(raw)) return err(new ConfigError('invalid config'))
  return ok(JSON.parse(raw))
}
```

Use `ResultAsync.fromPromise()` or `Result.fromThrowable()` to interop with a throwing API without a local try/catch. If the throw-based contract genuinely can't be wrapped that way, define a package-local base error and subclass it for the boundary:

```ts
abstract class BoundaryError extends Error {
  constructor(message: string, cause: unknown) {
    super(message, { cause })
    this.name = new.target.name
  }
}

class DataSourceBoundaryError extends BoundaryError {}
```

When `error_tracking` or `is_web_app` is enabled, call `captureWithFingerprint` from `@fohte/service-kit/observability` immediately before rethrowing to give the error a stable Sentry fingerprint.

Catch the exception, wrap it in the boundary-specific subclass, and rethrow it — `no-restricted-syntax` bans `try`/`throw` as separate selectors, so both the `try` and the `throw` need their own `eslint-disable-next-line no-restricted-syntax` comment explaining why.

## Sentry request error reporting

### Node.js

Register the framework's shared error handler (for Hono, `app.onError`) and call `captureWithFingerprint(error, ['api.unhandled-error', '{{ default }}'], ...)` there for unexpected request errors that become 5xx responses. Do not send expected 4xx errors.

## Designer-led UI changes

If `~/ghq/github.com/fohte/designs` is not cloned, treat this repository as having no designer; otherwise, fetch its latest refs and check whether its directory exists in `origin/HEAD`:
`git -C ~/ghq/github.com/fohte/designs fetch --quiet origin || true`
`git -C ~/ghq/github.com/fohte/designs ls-tree -d --name-only origin/HEAD "meshi/"`

If the fetch fails, continue with the existing `origin/HEAD`; if `ls-tree` fails, treat designer status as unknown, stop UI implementation, and report the error.

In repositories with a designer, do not implement a change that affects anything visible on screen (copy, keyboard guidance, input or button shapes, layout, colors, or status indicators) until the corresponding artboard is merged in `fohte/designs`. Match the implementation to the artboard in `meshi/<app>/screens/project/`. If the post-change screen is not shown in a merged artboard, stop implementation and have the design prepared first.

## Storybook

### Write a story for every presentational component

Every presentational component under `web/src/components/` should have a co-located `.stories.tsx` file matching the component's filename (e.g. `web/src/components/card.tsx` pairs with `web/src/components/card.stories.tsx`). If a source file exports multiple components, give each one its own `<component-name>.stories.tsx` file instead of matching the source filename. Write one story per meaningful state/variant of the component.

### Extract route-inline UI that has its own appearance or state

Stories are the only thing the `vrt` CI check renders and screenshots. A route file is never rendered by a story, so UI written inline in a route — a `<select>`, a checkbox, a column header, an empty state, a full-screen loading/not-found view — has no visual-regression coverage even when every presentational component under `web/src/components/` has a story.

Keep data fetching, URL parameter handling, and composition of already-storied components in the route. Extract into `web/src/components/` (with a story) anything with its own visual appearance or state, even a few lines of JSX, so the VRT check can render it.

### Give each story a descriptive `name`

Write a short, natural-language sentence describing the rendered state, including the detail that distinguishes it from sibling stories. Splitting the story's export name into words (e.g. `open editor shows next preview`) does not describe the state as a sentence; write something like `the editor shows the next preview` instead. The `name` is displayed in Storybook.

### A story is a prop-driven visual state, not a behavior test

A story's args fully determine what renders; the story never clicks, types, or otherwise interacts to reach that state. `fohte/no-play-in-stories` (`@fohte/eslint-config`) rejects a `play` function on a story or its `meta`, and rejects `parameters.screenshot.skip`, because the `vrt` check screenshots every story as rendered — an interaction-driven story produces whatever the `play` function happens to leave on screen at screenshot time, not a stable state.

For a state that would otherwise take interaction to reach — an open menu/popover/dialog, a field mid-edit — expose it through props (e.g. `open`/`defaultOpen`) instead of driving it with a `play` function, adding the prop or extracting a presentational subcomponent into a separate file if the component doesn't already support it. Test the interaction itself (click, type, assert) in a co-located `.test.tsx` file, not in a story.

### Prefer Storybook over manual browser checks

When you need to check how a component looks in a given state, write or update its story and verify it with `cd web && pnpm run storybook:screenshot -- --changed origin/main` (swap `origin/main` for this repo's default branch if it differs) instead of starting a dev server and driving a browser manually. Dropping the ref limits `--changed` to staged/unstaged files only, so it silently runs nothing once the change is committed. The `vrt` CI check already renders and diffs every story on every PR, so this scoped run is enough — running the full `storybook:screenshot` suite instead keeps a headless Chromium instance (a multi-process browser, not a single lightweight process) busy per worker for as long as it takes to get through every story, competing with any other concurrent session or worktree for the same machine's CPU and memory.

## Visual Regression Testing (VRT)

### Understand why the `vrt` check fails

The `vrt` CI check renders Storybook stories to screenshots and compares them against the `main` baseline with reg-suit. A failure (`Visual differences detected`) means the pixel diff exceeded reg-suit's `matchingThreshold`, not that something is broken. Open the custom VRT report linked from the PR and compare the actual, expected, and diff images to judge whether the change is intentional.

The `vrt` check captures each story at desktop (1280x800) and mobile (375x667) widths. Add the `mobile-only` tag to a story that should not be captured at desktop width, or `desktop-only` to one that should not be captured at mobile width.

### Never add the `vrt-approved` label yourself

The `vrt-approval` workflow treats the `vrt-approved` label as confirmation that a human reviewed the diff images and approved them. Only a human can make that visual judgment, so after inspecting the diff, ask the user to review it and add the label themselves — do not add it yourself even if the diff looks correct.

## Test code rules

### Assert on the whole output with a single equality check

Treat each test as a spec: build the expected output as one literal value (object, struct, JSON, array, etc.) and compare it to the actual output with a single equality assertion. Do not split the assertion into per-field checks, and do not use partial matchers (substring contains, `toContain`, `toMatchObject`, prefix/suffix checks, regex-on-substring, etc.). Partial matches silently ignore unexpected fields and extra elements, so the test stops working as a spec the moment the shape of the output changes.

```ts
// bad: picks fields one by one — silent on any new/changed field
const ev = run()
expect(ev.path).toBe('/a')
expect(ev.event).toBe('ok')
expect(ev.message).toContain('done')

// good: one literal, one equality — any drift in shape fails the test
expect(run()).toEqual({
  path: '/a',
  event: 'ok',
  message: 'done',
})
```

For dynamic fields (timestamps, UUIDs, random IDs), normalize them in a helper before the comparison (e.g. replace with a fixed placeholder) so the full output can still be asserted in one equality check. Do not weaken the assertion to dodge the dynamic value.

## Validate external I/O with zod

Use `zod` to define schemas at every external I/O boundary — HTTP responses parsed from `res.json()`, MCP tool inputs / outputs, env-derived structured payloads, anything coming in from a process other than this one. Parse with `safeParse` (or `parse`) and surface the failure as a typed domain error so the caller can tell the wire format failed; never cast the raw `unknown` to the wire type with `as`.

In-process boundaries (data structures handed between modules we own) stay on plain TypeScript types — there's no untrusted input to validate, and adding `parse` there only costs runtime without buying safety.

## DB-backed tests: per-test transaction, never DROP / TRUNCATE

Tests that touch Postgres get their isolation from a per-test transaction that is rolled back at the end of the test. They do not DROP the schema, re-run migrations, or TRUNCATE tables.

- Migrations run **once** per vitest process via the `globalSetup` in `vitest.config.ts`. After that, the schema is read-only fixture state.
- Each test takes its `tx` from `setupTx()` in `server/src/test/db.ts`. `setupTx` wires `beforeEach`/`afterEach` to reserve a pooled connection, open a `BEGIN`, and `ROLLBACK` on exit. Concurrent tests in other files run in their own snapshots and never see each other's writes, so file parallelism stays on.
- Tests for a repository that builds a `drizzle(sql)` instance internally use `setupDrizzleTx()` instead (see "Drizzle usage" below) — same rollback guarantee, with the `.options` compatibility fix drizzle needs applied.
- Read-only assertions against the migrated schema use `getTestSql()` directly — no transaction needed when nothing is mutated.
- Never call `TRUNCATE`, `DROP SCHEMA`, or `runMigrations` inside a test or its `beforeAll`. If a test needs that, the design is wrong — fix the isolation, not the symptom.

```ts
describeIfDb('something', () => {
  const getTx = setupTx()

  it('does the thing', async () => {
    const tx = getTx()
    await tx`INSERT INTO foo (...) VALUES (...)`
    expect(await query(tx)).toEqual(...)
    // afterEach ROLLBACKs — no cleanup needed.
  })
})
```

## Drizzle usage: query builder vs raw SQL

Two ways of talking to Postgres coexist in this codebase, and each is deliberate:

- The drizzle query builder (`.select()` / `.insert()` / `.update()` / `.delete()`) is for single-table CRUD, including simple joins. Column and value types are checked against the schema and `.returning()` infers its row type. `server/src/adapters/db/drizzle-user-profile-repository.ts` and `server/src/domain/meal-log/drizzle-meal-log-repository.ts` are the reference examples.
- Multiple CTEs, `UNION ALL`, window functions, PostgreSQL extensions (`similarity()`, `%`, `LATERAL`), and expression-based `GROUP BY` (e.g. `to_char(date_trunc(... AT TIME ZONE ...))`) can't be expressed with the query builder — it would bottom out in a raw SQL tagged template fragment anyway and lose the type safety. Write these as a `postgres.Sql` tagged template and parse the result with zod. `server/src/domain/food-matcher/drizzle-food-matcher.ts` and `server/src/domain/meal-history/mealHistoryService.ts` follow this pattern.
- A drizzle instance can't be built directly on top of a transaction-scoped `Sql` from postgres-js: drizzle-orm's postgres-js session reads `client.options.parsers`/`client.options.serializers` while constructing, but both `setupTx()`'s reserved connection (`sql.reserve()`) and `sql.begin()` rebuild the tagged-template function from scratch internally and never copy `.options` onto it — `drizzle(tx)` throws `Cannot read properties of undefined (reading 'parsers')` either way. Repositories that call `drizzle(sql)` internally (e.g. `createDrizzleMealLogRepository`) use `setupDrizzleTx()` from `server/src/test/db.ts` instead of `setupTx()` in their unit tests — it copies `.options` (pool-wide, connection-agnostic type parser config, identical for every connection in the pool) onto the reserved connection before handing it back, which is enough for `drizzle()` to construct successfully. `server/src/integration/meshi.integration.test.ts` predates this helper and applies the same `.options` fix by hand via its own `prepareTxForDrizzle()`, plus a snapshot/restore of the timestamp type handlers — `drizzle()`'s construction step flips those to identity pass-through globally on the shared `.options` object, so code sharing the same connection that expects postgres-js's normal Date/jsonb parsing needs to restore them afterward. Without the `.options` copy at all, the only fallback is a non-transactional connection (`getTestSql()`) with manual per-test cleanup, which was tried first and reintroduces cross-file flakiness under file parallelism: a row committed by one file's test can transiently pollute another file's unfiltered aggregate query (e.g. `SELECT count(*) FROM food_masters`) before cleanup runs.

## Test seeds: borrow row types from the drizzle schema

Seeding a test row is a single-row `INSERT`, the case where drizzle's schema types pay off most. Seeds stay `postgres.Sql` tagged templates (so they work with `setupTx()`, `setupDrizzleTx()`, and the plain `getTestSql()` connection alike) — only the argument types are borrowed from `typeof <table>.$inferInsert` in `server/src/db/schema.ts`, so a typo'd column name or a missing required column fails to compile instead of silently seeding the wrong row.

`server/src/test/seed.ts` collects one helper per table (`seedFoodMaster`, `seedMealLog`, `seedNutrientDefinition`, ...). New tests should seed through these helpers instead of writing `INSERT INTO ...` directly; not every existing test has been migrated yet.
