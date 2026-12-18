# Runtime and dependency maintenance

## Runtime and builds

- `.tool-versions` pins the exact Node.js version for local development and CI.
- Vercel selects Node.js `26.x` from `package.json` (`engines.node`). Recorded 2026-12-18.
- Keep pnpm in `.tool-versions` and `package.json` (`packageManager`) in sync.
  CI reads Node.js and pnpm from `.tool-versions`. Match the CI PostgreSQL image
  tag to the PostgreSQL pin.
- `vercel.json` runs `pnpm db:migrate` before `pnpm build`, including on Preview
  builds. Vercel project `shopping-list` defines `DATABASE_URL` and
  `DATABASE_URL_UNPOOLED` for both Production and Preview. Verified with
  `vercel env ls` on 2026-12-18; values are hidden, so the Preview and Production
  databases may be the same. Treat a review branch push as a possible migration
  against the live database. Publish only branches that add no migration files, or
  verify the target first. Recent PRs (#85 to #87) published Preview deployments
  this way.

## Holds and prereleases

- Drizzle ORM and Kit stay at `1.0.0-rc.4`. Kit `1.0.0-rc.6` rejects the tracked
  snapshot in both `db:check` and `db:generate` and requires `drizzle-kit up`.
  The stable tags (`0.45.4` and `0.31.11`) predate the 1.0 migration line.
  Review the snapshot conversion and verify migrations on fresh and existing
  disposable databases before upgrading. Rechecked 2026-12-18: Drizzle rc.6 is still the newest tag and Kit rc.6 still
  fails `db:check`.
- Nitro `3.0.261211-rc` is the latest release and has no stable release. Recheck
  when Nitro ships a stable release. Checked 2026-12-18.
- Babel still pins `gensync` `1.0.0-beta.2` and uses `@jridgewell/gen-mapping`
  `0.4.0-beta.0`. The former has no stable release; the stable gen-mapping tag
  is on the older `0.3` line. Recheck when Babel selects stable versions.
  Checked 2026-12-18.
- Vercel CLI's optional builders still select Micro `9.3.5-canary.3` and
  Rolldown `1.0.0-rc.1` despite newer stable releases. The optional WASI
  dependencies in the CLI graph report missing `@emnapi/core` and
  `@emnapi/runtime` peers. Linux x64 uses native bindings; WASI was not tested.
  Recheck when the builders update these dependencies. Checked 2026-12-18.

## Audit overrides

Remove an override when the upstream parent selects a fixed version. Removal
checks still selected older versions on these edges. Checked 2026-12-18.

| Parent                                                     | Dependency and version                                 |
| ---------------------------------------------------------- | ------------------------------------------------------ |
| `@vercel/container`, `@vercel/fun`                         | `tar` 7.5.24                                           |
| `@vercel/static-config`                                    | `ajv` 8.20.0                                           |
| `@vercel/python-analysis`                                  | `minimatch` 10.2.6, `js-yaml` 4.3.2, `smol-toml` 1.9.1 |
| `@vercel/container`, `@vercel/rust`, `@vercel/cli-support` | `smol-toml` 1.9.1                                      |
| `@vercel/node`                                             | `path-to-regexp` 6.3.0, `undici` 6.29.1                |
| `@vercel/fun`, `@vercel/redwood`                           | `semver` 7.8.6 and 6.3.2                               |
| `@vercel/remix-builder`                                    | `path-to-regexp` 6.3.0                                 |
| `@vercel/backends`, `@vercel/hono`, `@vercel/express`      | `path-to-regexp` 8.4.2                                 |
| `@vercel/cli-config` 0.3.1                                 | `zod` 4.6.7; 0.5.0 already selects this version        |

## Open audit findings

`pnpm audit` reports 42 findings (27 high, 12 moderate, 3 low), all transitive
in the Vercel CLI development graph. `pnpm audit --prod` reports zero. Checked
2026-12-18.

| Dependency              | Findings                                                                                                                                           | Blocker                                                                                                            |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `undici` 5.29.0         | 16, listed below                                                                                                                                   | `@vercel/cli-support` pins 5.29.0. No patched 5.x release.                                                         |
| `@fastify/busboy` 2.1.1 | [GHSA-x8mw-p69m-v3mx](https://github.com/advisories/GHSA-x8mw-p69m-v3mx), [GHSA-gxm5-99cw-xjw9](https://github.com/advisories/GHSA-gxm5-99cw-xjw9) | Undici 5 expects Busboy 2.x; fixes are in 3.x.                                                                     |
| `minimatch` 10.2.6      | [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249), [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4) | Python analysis still selects 10.x or earlier. Fixes are in 11.x.                                                  |
| `tar` 7.5.24            | 22, listed below                                                                                                                                   | The CLI builders still select 7.x. The 7.5.24 override fixes one advisory; remaining fixes require at least 8.0.2. |

Undici advisories: `GHSA-g9mf-h72j-4rw9`, `GHSA-2mjp-6q6p-2qxm`,
`GHSA-vrm6-8vpv-qv8q`, `GHSA-v9p9-hfj2-hcw8`, `GHSA-4992-7rv2-5pvq`,
`GHSA-p88m-4jfj-68fv`, `GHSA-g8m3-5g58-fq7m`, `GHSA-8xcm-r25x-g524`,
`GHSA-m8rv-5g2x-5cg5`, `GHSA-v3r7-h72x-cjcm`, `GHSA-35p6-xmwp-9g52`,
`GHSA-r53p-7pc4-xj5r`, `GHSA-2m5v-pch6-74hx`, `GHSA-qrxm-fqhp-jwvm`,
`GHSA-9fm3-97px-rjf6`, `GHSA-vxpw-j846-p89q`.

Tar advisories: `GHSA-25mm-r35j-6hgm`, `GHSA-mhqm-9wj8-w7r4`,
`GHSA-jmj2-9c5q-vw73`, `GHSA-hqgx-p3r3-2cfg`, `GHSA-gvrf-jx37-rjv5`,
`GHSA-6wwr-g865-f46r`, `GHSA-4pf9-5fpx-xmr6`, `GHSA-3wwj-8j6r-q339`,
`GHSA-98v3-7xjr-fg83`, `GHSA-wpwg-r92p-fjjh`, `GHSA-rgjp-p5j7-w36x`,
`GHSA-qv2w-fc3h-pm27`, `GHSA-p96f-8xj2-g85p`, `GHSA-mpg7-vg3p-wc3m`,
`GHSA-ffhw-4r4q-5cwv`, `GHSA-7c32-79xj-j3jp`, `GHSA-72fp-85cc-g945`,
`GHSA-xm6h-2993-3ch9`, `GHSA-9hmx-4f52-v64x`, `GHSA-9239-v992-p74f`,
`GHSA-5qxq-cgm8-6j7r`, `GHSA-343g-5v7x-x325`.

Recheck when Vercel updates these dependency ranges. Do not force incompatible
major versions into the CLI graph.

## Local verification

Run `pnpm test:e2e` and `PLAYWRIGHT_PRODUCTION=1 pnpm test:e2e` headless.
Use a free `PLAYWRIGHT_BASE_URL` port for each run. Run each command directly with
visible output and a finite timeout. Do not pipe E2E or server commands through
`tail`, `head`, or `tee`. The development run skips one production-only test. The
guarded E2E runner migrates a disposable, workspace-local database without writing
`.env.local`; `pnpm setup:local` writes that file. For a local Vercel preset build
without deploying or running migrations, run `NITRO_PRESET=vercel pnpm build`.

`pnpm test` can fail `server/auth.server.test.ts` ("revokes old sessions after
password changes (rememberMe: false)") with a 5 s timeout when the full suite
runs in parallel. The test passes when run alone. Seen 2026-12-17 on the
baseline and after the update; the cause is not fixed.
