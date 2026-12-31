# Runtime and dependency maintenance

## Runtime and builds

- `.tool-versions` pins Node.js, pnpm, and PostgreSQL for local development. CI reads Node.js and
  pnpm from that file. Keep the PostgreSQL service image and `package.json`'s `packageManager` in
  sync with the pins.
- Vercel uses Node.js `26.x` from `package.json` (`engines.node`), not the `24.x` dashboard default.
  Build logs for the last release show Node.js `26.x` and Corepack using the `packageManager` pin.
  Checked 2026-12-31.
- The Vercel `shopping-list` project uses `master` for Production and exposes system environment
  variables. `vercel.json` runs `pnpm db:migrate` only when `VERCEL_ENV` is `production`. Preview
  builds skip migrations; missing or unknown values fail before the build. Do not disable system
  environment variables or run Preview against a database that has not been prepared separately.
  The Preview database target was not verified. Do not use Preview for write tests until you verify
  it is isolated. Checked 2026-12-31.

## Holds and prereleases

- Drizzle ORM and Kit stay at `1.0.0-rc.4`. With both at `1.0.0-rc.6`, `db:check` rejects the
  tracked snapshot and requires `drizzle-kit up`. The latest stable tags (`0.45.4` and `0.31.11`)
  predate the 1.0 migration line. Review the snapshot conversion and verify migrations on fresh
  and existing disposable databases before upgrading. Checked 2026-12-31.
- Babel still selects `gensync` `1.0.0-beta.2` and `@jridgewell/gen-mapping` `0.4.0-beta.0`.
  `gensync` has no stable release and stable gen-mapping is on the older `0.3` line. Recheck when
  Babel selects stable versions. Checked 2026-12-31.
- Vercel CLI optional builders still select Micro `9.3.5-canary.3` and Rolldown `1.0.0-rc.1`.
  Optional WASI dependencies report missing `@emnapi/core` and `@emnapi/runtime` peers. Linux x64
  uses native bindings; WASI was not tested. Recheck when the builders update. Checked 2026-12-31.

## Audit overrides

Remove an override when the upstream parent selects a fixed version. Removal checks still
selected older versions on these edges. Checked 2026-12-31.

| Parent                                                     | Dependency and version                                 |
| ---------------------------------------------------------- | ------------------------------------------------------ |
| `@vercel/container`, `@vercel/fun`                         | `tar` 7.5.24                                           |
| `@vercel/static-config`                                    | `ajv` 8.20.0                                           |
| `@vercel/python-analysis`                                  | `minimatch` 10.2.6, `js-yaml` 4.3.3, `smol-toml` 1.9.1 |
| `@vercel/container`, `@vercel/rust`, `@vercel/cli-support` | `smol-toml` 1.9.1                                      |
| `@vercel/node`                                             | `path-to-regexp` 6.3.0, `undici` 6.29.2                |
| `@vercel/fun`                                              | `semver` 7.8.6                                         |
| `@vercel/remix-builder`                                    | `path-to-regexp` 6.3.0                                 |
| `@vercel/backends`, `@vercel/hono`, `@vercel/express`      | `path-to-regexp` 8.4.2                                 |

## Open audit findings

`pnpm audit` reports 37 findings (21 high, 11 moderate, 5 low), all transitive in the Vercel CLI
optional builder graph. `pnpm audit --prod` reports zero. Checked 2026-12-31.

| Dependency         | Findings                                                                                                                                           | Blocker                                                                                                  |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `glob` 14.0.9      | [GHSA-ph72-6qx5-m2gq](https://github.com/advisories/GHSA-ph72-6qx5-m2gq), [GHSA-w4g8-mp59-hhc3](https://github.com/advisories/GHSA-w4g8-mp59-hhc3) | `@vercel/nft` expects 14.x. Fixes require at least 15.0.14.                                              |
| `minimatch` 10.2.6 | [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4), [GHSA-g3hv-75wg-m249](https://github.com/advisories/GHSA-g3hv-75wg-m249) | `@vercel/python-analysis` expects 10.x. Fixes require at least 11.0.8.                                   |
| `tar` 7.5.24       | 33, listed below                                                                                                                                   | `@vercel/container`, `@vercel/fun`, and `@mapbox/node-pre-gyp` expect 7.x. Fixes require at least 8.2.1. |

Tar advisories: `GHSA-25mm-r35j-6hgm`, `GHSA-2h56-6pjq-xv8m`, `GHSA-343g-5v7x-x325`,
`GHSA-3wwj-8j6r-q339`, `GHSA-4pf9-5fpx-xmr6`, `GHSA-5mp5-f8vr-fwgg`, `GHSA-5qxq-cgm8-6j7r`,
`GHSA-5vw7-xqq4-x9hg`, `GHSA-6wwr-g865-f46r`, `GHSA-72fp-85cc-g945`, `GHSA-7c32-79xj-j3jp`,
`GHSA-8282-h5g3-523j`, `GHSA-844h-fxvq-x544`, `GHSA-9239-v992-p74f`, `GHSA-98v3-7xjr-fg83`,
`GHSA-9hmx-4f52-v64x`, `GHSA-9pfw-68pj-348w`, `GHSA-ffhw-4r4q-5cwv`, `GHSA-fv35-hr65-fh5c`,
`GHSA-gvrf-jx37-rjv5`, `GHSA-hjrx-998g-jwmr`, `GHSA-hqgx-p3r3-2cfg`, `GHSA-jmj2-9c5q-vw73`,
`GHSA-mhqm-9wj8-w7r4`, `GHSA-mpg7-vg3p-wc3m`, `GHSA-p4w4-63wp-74wq`, `GHSA-p96f-8xj2-g85p`,
`GHSA-q375-c72j-q2hj`, `GHSA-qm2x-gh7j-rqqf`, `GHSA-qv2w-fc3h-pm27`, `GHSA-rgjp-p5j7-w36x`,
`GHSA-wpwg-r92p-fjjh`, `GHSA-xm6h-2993-3ch9`.

Recheck when Vercel updates these dependency ranges. Do not force incompatible major versions into
its CLI graph.

## Local verification

CI runs lint, type checks, migrations on a disposable service, development E2E, and a production
build. It does not run unit tests, `db:check`, format checks, or production E2E.

Run `pnpm test:e2e` and `PLAYWRIGHT_PRODUCTION=1 pnpm test:e2e` headless. Use a free
`PLAYWRIGHT_BASE_URL` port for each run. Run each command directly with visible output and a
finite timeout. Do not pipe E2E or server commands through `tail`, `head`, or `tee`. Development
E2E skips the production-only navigation test. The guarded E2E runner migrates a disposable,
workspace-local database without writing `.env.local`; `pnpm setup:local` writes that file. For a
local Vercel preset build without deploying or running migrations, run `NITRO_PRESET=vercel pnpm build`.

The full unit suite previously timed out in `auth.server.test.ts` during the password-change
session-revocation test. The test passed alone on 2026-12-17, and the full suite passed on
2026-12-31. Recheck it in isolation if the timeout recurs.
