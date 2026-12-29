# ihb-redirect-app

Instructions for AI coding agents working in this repository. Claude Code reads this
file through `CLAUDE.md`; other agents read it directly. Keep it under 150 lines:
it loads into every session.

## Project

A Next.js app that sends the old shops of the in-house brands to their new pages. It
answers for www.wolstead.com, www.yaxell.com.au and salisburyandco.com.au, each with its
own list. It began as a copy of `kwh-redirect-app`, and `package.json` still has that
name.

## How to run it

- Set up: `pnpm install --frozen-lockfile`. Vercel installs with pnpm too.
- Build: `pnpm build`.
- Test: none is set up. Run the app and send a request with the `Host` header of a brand.
- Lint: `pnpm lint`.
- Run it locally: `pnpm dev`, on port 3000.

## Where things live

- `middleware.ts`: finds the list for the host name, looks up the path and redirects.
- The three `Shopify redirects - *.csv` files: the lists people edit, one for each brand.
- `scripts/gen-redirect-map.mjs`: turns the three files into `redirect-map.json`.
- `redirect-map.json`: made by that script, and what the app reads.

## General work

This repo fits none of the kinds kwh-pantry has a recipe for, so the lines here and under
"How to run it" tell an agent how it works. Another shelf may still suit it, such as
kwh-cloud for Google Cloud and Terraform or kwh-data for BigQuery: `/kwh:shop` lists them.

Before writing or reviewing code, load the kwh-delivery shelf's `kwh-engineering-standards`
skill, KWH's coding standards for every repo. That shelf's `/spec`, `/plan`, `/build` and
`/review` take a change from an idea to a reviewed pull request. The kwh-security shelf's
`security-and-hardening` skill covers input, sign-in and secrets.

These are this repo's own answers, not copied from a shelf, so they hold where a skill
differs:

- Language and framework: TypeScript on Next.js 16.
- Run it locally: as above.
- Where it runs, and what deploys it: Vercel, and a merge to `main` puts it live.
- Branches: work starts from `main` and its pull request goes to `main`.

Never guess a command, and never report a change as built or tested when no command ran.

## Rules

- AU English. Dates people read as DD/MM/YYYY. A date that a program reads keeps the
  format it expects, such as YYYY-MM-DD. Currency in AUD.
- Sales and GP figures are ex-GST; label them "(ex-GST)".
- No personal data (PII) in code, logs, tests, fixtures, prompts or commits.
- Never print or commit secrets. `.env` files and key files stay out of the repo.
- Production data and infrastructure change only through the reviewed pipeline,
  never from an agent session.

This repository's own rules:

- Never edit `redirect-map.json` by hand. Change the CSV file, then run
  `pnpm gen-redirects`.
- Do not use the two older scripts, `salisbury-csv-to-redirect-map.mjs` and
  `yaxell-csv-to-redirect-map.mjs`. Each reads one brand only.
- Every redirect is a 301, which browsers and search engines remember. Check each new
  address before it goes live, because a wrong one is hard to take back.
- There are two lock files here. Vercel installs from `pnpm-lock.yaml` and does not read
  `package-lock.json`, so change packages with pnpm.

## Agent tooling

Shared agent content (skills, agents, commands, hooks) comes from the kwh-pantry
marketplace. The shelves this repo uses are listed under `enabledPlugins` in
`.claude/settings.json`. Run `/kwh:shop` to see and add others.

The cart does not load a shelf by itself. Once the organisation's Claude settings switch
kwh, kwh-guardrails, kwh-delivery and kwh-security on for everyone, nothing has to be
installed for these four in a session signed in with the organisation's Claude account.
Until then, each engineer runs these steps once per clone.

First, once per machine, add the marketplace. Run this in a folder outside any repo:

```bash
claude plugin marketplace add Kitchen-Warehouse/kwh-pantry
```

Then run these at the root of the clone:

```bash
claude plugin install kwh-guardrails@kwh-pantry --scope local
claude plugin install kwh@kwh-pantry --scope local
claude plugin install kwh-delivery@kwh-pantry --scope local
claude plugin install kwh-security@kwh-pantry --scope local
```

Any other shelf in the cart always needs its own install:
`claude plugin install <shelf>@kwh-pantry --scope local`. If a shelf does not load in a
session here, first check whether the engineer switched it off: the disable command below
sets it to `false` in `.claude/settings.local.json`. If so, ask whether they want it back
on. If not, its install is missing.

To keep a shelf off in a clone, run at the clone's root
`claude plugin disable <shelf>@kwh-pantry --scope local`. That does not switch off the
four above once the organisation's settings turn them on.

Do not copy pantry content into this repo. Fix it in kwh-pantry instead, so every
repo gets the fix.

Claude-only notes go in `CLAUDE.md` below its `@AGENTS.md` line.
