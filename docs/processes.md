# Processes

English is the source of truth. Spanish mirror: [processes.es.md](processes.es.md).

This index describes how the `stdm-la/wp-dev-day-2026` repository is set up and how its history actually records change. It does not add a workflow the repository has not used.

## Purpose and scope

STDM ([stdm-la.com](https://stdm-la.com), Costa Rica) works in three verticals: IT, Digital Marketing, and Technical Support. This repository belongs to the `stdm-la` GitHub organization. Which vertical owns it is **TBD: to be confirmed by STDM**.

In the tree, the project is the Create T3 App scaffold named `wp-dev-day-2026` (`ct3aMetadata.initVersion` `7.40.0`). The GitHub description is `Repository builded on WordPress Dev Day 2026`. The product goal beyond that scaffold is **TBD: to be confirmed by STDM**. See the [root README](../README.md) for the stack, the single-commit history, and the commands that exist.

These process notes cover:

- What is in the repository and how a checkout is installed.
- How branches and pull requests have worked so far, from git history and GitHub repository settings.
- Where each written process lives.

They do not cover a production deploy, a CI pipeline, or an automated test suite. Those are not configured in the repository. See [Known follow-ups](#known-follow-ups).

## Repository setup

- Canonical remote: `https://github.com/stdm-la/wp-dev-day-2026.git`
- Default branch: `main`
- Visibility: public. The repository is not archived.
- Package manager: `pnpm@10.29.3`, lockfile `pnpm-lock.yaml`
- Local install, environment file, database scripts, dev server, typecheck, and Biome: [local setup](processes/local-setup.md)

`package.json` does not declare `engines`. Locked Next.js `15.5.12` declares `node: ^18.18.0 || ^19.8.0 || >= 20.0.0`. A standard Node.js version for STDM is **TBD: to be confirmed by STDM**.

There is no `.github/` directory, no `CONTRIBUTING` file, no pull request template, and no `CODEOWNERS` file.

## Branch and PR workflow

Observed from git history and from the GitHub repository object (read while writing this page):

- `main` is the default branch and the only branch that existed before this documentation set. Its tip was `df99ec7` (`Initial commit`, Oscar Aleman `<oscar.aleman@stdm-la.com>`, 2026-02-21 10:32:52 -0600). That commit has no parent.
- GitHub, read on 2026-12-08, reported `main` as unprotected. Required status checks were off. No status-check contexts were configured.
- On that read, pull requests in state `all` were an empty list, and the repository issue count was 0.
- Repository merge settings reported by GitHub on that read: squash merge, merge commits, and rebase merge are allowed (`allow_squash_merge`, `allow_merge_commit`, `allow_rebase_merge` were true). Auto-merge was off. Deleting the head branch on merge was off. `pull_request_creation_policy` was `all`.
- No GitHub Actions workflows are defined (`total_count` 0 on that read), so a pull request has no workflow file in the repository to run.

The repository does not record a required reviewer, a branch name pattern, or a rule that changes must go through a pull request. The only change on `main` was committed there directly. The ongoing branch and review policy is **TBD: to be confirmed by STDM**.

## Process map

| Process | Document | In the repository |
| --- | --- | --- |
| Local setup (install, env, database scripts, dev server, `typecheck`, Biome) | [processes/local-setup.md](processes/local-setup.md) | Scripts in `package.json`; sample env in `.env.example`; schema in `src/env.js` |
| Continuous integration | — | No workflow files. GitHub Actions `total_count` is 0. |
| Deployment | — | No `Dockerfile`, `vercel.json`, `netlify.toml`, or other deploy manifest. `.gitignore` lists `.vercel`. `next.config.js` comments mention `SKIP_ENV_VALIDATION` for Docker builds. |
| Automated tests | — | No `test` script. No test files. No test-runner dependency in `package.json`. |

`pnpm typecheck` and `pnpm check` are the non-writing verification scripts that do exist. They are part of [local setup](processes/local-setup.md).

## Known follow-ups

No document in this repository was Spanish-only when this set was added, so none was left untranslated. The previous root `README.md` was the English Create T3 App default; it was replaced by the English README, and [README.es.md](../README.es.md) mirrors the new text.

Items the tree does not settle:

- Product purpose, and which STDM vertical owns the repository. **TBD: to be confirmed by STDM.**
- How the GitHub description (`Repository builded on WordPress Dev Day 2026`) relates to the Create T3 App scaffold. The source has no WordPress files. **TBD: to be confirmed by STDM.**
- The branch, review, and merge policy to use after the initial commit. **TBD: to be confirmed by STDM.**
- A Node.js version to standardize on, beyond the engines range declared by locked Next.js `15.5.12`. **TBD: to be confirmed by STDM.**
- Where GitHub OAuth client id and secret are issued, and which GitHub OAuth app callback URL list is authoritative. The code sets `redirectURI` to `http://localhost:3000/api/auth/callback/github`. **TBD: to be confirmed by STDM.**
- Which database command a new checkout should run. `db:generate`, `db:migrate`, `db:push`, and `db:studio` all exist. No migration directory is committed. **TBD: to be confirmed by STDM.**
- Whether `tablesFilter: ["wp-dev-day-2026_*"]` in `drizzle.config.ts` is intentional. Schema tables are named `post`, `user`, `account`, `session`, and `verification`. `src/server/db/schema.ts` contains the comment `Multi-project schema prefix helper` and does not define a prefix helper. **TBD: to be confirmed by STDM.**
- Whether `@auth/drizzle-adapter` should stay in `dependencies`. It is declared and not imported under `src/`. **TBD: to be confirmed by STDM.**
- `better-auth@1.4.18` in the lockfile declares an optional peer `drizzle-kit: >=0.31.4`. The direct devDependency locks `drizzle-kit` at `0.30.6`. Whether that gap matters is **TBD: to be confirmed by STDM.**
- Whether email-and-password sign-in is part of the product. `emailAndPassword.enabled` is `true` in `src/server/better-auth/config.ts`. `src/app/page.tsx` renders GitHub sign-in only. **TBD: to be confirmed by STDM.**
- Continuous integration, a deployment target, and an automated test runner. None are configured. **TBD: to be confirmed by STDM.**
- A license. The GitHub repository object has `license: null`, and the tree has no license file. **TBD: to be confirmed by STDM.**
- When to run `pnpm check:write` or `pnpm check:unsafe`. Both can edit files. **TBD: to be confirmed by STDM.**
