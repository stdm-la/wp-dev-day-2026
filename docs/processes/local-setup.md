# Local setup

English is the source of truth. Spanish mirror: [local-setup.es.md](local-setup.es.md).

This page lists the install, run, and check commands that `package.json` defines, and the environment variables that `.env.example` and `src/env.js` define. It does not add a test command. There is no `test` script.

STDM ([stdm-la.com](https://stdm-la.com), Costa Rica) owns the `stdm-la` organization that holds this repository. Which vertical (IT, Digital Marketing, or Technical Support) owns the local-setup standard is **TBD: to be confirmed by STDM**.

## Prerequisites

- Git.
- pnpm `10.29.3`, the `packageManager` value in `package.json`. The lockfile is `pnpm-lock.yaml`. There is no `package-lock.json` or `yarn.lock`.
- A Node.js version accepted by locked Next.js `15.5.12`: `^18.18.0 || ^19.8.0 || >= 20.0.0` (`engines` on `next@15.5.12` in `pnpm-lock.yaml`). `package.json` does not set `engines`. The version STDM wants contributors to use is **TBD: to be confirmed by STDM**.

## Checkout and install

```bash
git clone https://github.com/stdm-la/wp-dev-day-2026.git
cd wp-dev-day-2026
pnpm install
```

`pnpm install` is the install step that matches the committed lockfile. It is not a named `scripts` entry.

## Environment file

`.env.example` says to copy it to a gitignored `.env` and to keep secrets out of the example file. `.gitignore` ignores `.env` and `.env*.local`.

Names in `.env.example`, and the rules in `src/env.js`:

| Variable | Rule in `src/env.js` | Value in `.env.example` |
| --- | --- | --- |
| `BETTER_AUTH_SECRET` | Required string when `NODE_ENV` is `production`. Optional otherwise. | empty |
| `BETTER_AUTH_GITHUB_CLIENT_ID` | Required string. | empty |
| `BETTER_AUTH_GITHUB_CLIENT_SECRET` | Required string. | empty |
| `DATABASE_URL` | Required URL string (`z.string().url()`). | `file:./db.sqlite` |
| `NODE_ENV` | `development`, `test`, or `production`. Default `development`. | not listed in `.env.example` |

`emptyStringAsUndefined` is `true`, so an empty string does not satisfy a required string. `SKIP_ENV_VALIDATION` skips that schema when set (`src/env.js`). `next.config.js` imports `./src/env.js` and its comment says to run `build` or `dev` with `SKIP_ENV_VALIDATION` to skip env validation, noting Docker builds as the case that comment calls out. No Dockerfile is in the repository.

`src/server/better-auth/config.ts` sets the GitHub provider `redirectURI` to `http://localhost:3000/api/auth/callback/github`. Where the OAuth client id and secret come from is **TBD: to be confirmed by STDM**.

`emailAndPassword.enabled` is `true` in that same config. The home page does not render an email-and-password form. Whether that flag is intentional is **TBD: to be confirmed by STDM**.

## Database scripts

`package.json` defines:

```bash
pnpm db:generate  # drizzle-kit generate
pnpm db:migrate   # drizzle-kit migrate
pnpm db:push      # drizzle-kit push
pnpm db:studio    # drizzle-kit studio
```

`drizzle.config.ts` reads `env.DATABASE_URL`, uses dialect `sqlite`, and points `schema` at `./src/server/db/schema.ts`. It sets `tablesFilter` to `["wp-dev-day-2026_*"]`. The tables in that schema file are `post`, `user`, `account`, `session`, and `verification`.

No Drizzle migration directory is committed. `.gitignore` ignores `db.sqlite` (and `db.sqlite` under `prisma/`). The repository does not say which of the four scripts a fresh checkout should run. **TBD: to be confirmed by STDM.**

## Dev server, production scripts

```bash
pnpm dev       # next dev --turbo
pnpm build     # next build
pnpm start     # next start
pnpm preview   # next build && next start
```

`dev` does not pass a port. The GitHub callback in `src/server/better-auth/config.ts` uses port `3000` on `localhost`.

`src/server/api/trpc.ts` applies a timing middleware on every procedure. In development (`t._config.isDev`) that middleware waits `Math.floor(Math.random() * 400) + 100` milliseconds before continuing, and logs `[TRPC] <path> took <ms>ms to execute`.

Routes defined in source:

- `/` — `src/app/page.tsx`
- `/api/trpc/*` — `src/app/api/trpc/[trpc]/route.ts`
- `/api/auth/*` — `src/app/api/auth/[...all]/route.ts`

These docs were written from the source. They are not a record of a successful local run.

## Checks that exist

There is no `pnpm test` script, no committed test file, and no Jest, Vitest, or Playwright dependency in `package.json`. The lockfile names `vitest` only as an optional peer range of `better-auth`, and `@playwright/test` only as an optional peer range of `next`. Neither is recorded as an installed package in the lockfile.

```bash
pnpm typecheck   # tsc --noEmit
pnpm check       # biome check .
```

`pnpm check:write` and `pnpm check:unsafe` run Biome with `--write` (the unsafe variant also passes `--unsafe`). They can modify files. The repository does not say when to use them. **TBD: to be confirmed by STDM.**

Biome config is `biome.jsonc` (formatter and recommended linter rules on, including the nursery rule `useSortedClasses` at warn). `typecheck` uses `tsc --noEmit` with the options in `tsconfig.json` (`strict`, `noUncheckedIndexedAccess`, `checkJs`).
