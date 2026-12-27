---
description: Sync tooling and Node process names from this template to sibling TypeScript projects
argument-hint: [project-name|all]
---

# TypeScript Template Sync

This project is the source of truth — a working exemplar — for TypeScript/Node project configuration. Syncing a sibling means making its config files match this template's and carrying over its Node process-naming convention.

Template path: !`pwd`

## Managed files

`.mise/config.toml`, `package.json`, `pnpm-workspace.yaml`, `.pre-commit-config.yaml`, `.github/workflows/*.yml`, `justfile`, `.fallowrc.jsonc`, `.markdownlint.jsonc`, `.markdownlint-cli2.jsonc`, `.yamllint.yaml`, `renovate.json`, `.oxfmtrc.json`.

- `vite.config.ts` — only its `check`, `lint`, and `run.tasks` blocks. The template has no `fmt` block: formatting settings live in `.oxfmtrc.json`, and `check.fmt: false` keeps `vp check` from running Vite+'s bundled oxfmt; remove any `fmt` block a project still carries. Copy the `lint` block whole: top-level `plugins`, `categories`, `rules`, `env`, `options`, and every template override, including the per-language `**/*.{js,jsx}`, `**/*.{ts,tsx}`, and test overrides that carry the hand-picked rules. Project-specific `ignorePatterns` entries, extra overrides for the project's own files, and extra tasks are placeholders. Plugins, `build`, `server`, and other Vite options belong to the application.
- `.github/dependabot.yml` — schedule, cooldown, limits, labels, commit-message, and the `github-actions` entry match the template. npm `groups` are placeholders: keep the template's groups for packages the project uses and add groups for its own lockstep dependencies. The npm `ignore` entry for `vite-plus` is managed too: Renovate owns vite-plus, so a project carries that ignore only together with the template's `renovate.json`, never one without the other.
- `.gitignore` — the template's entries are the baseline every project carries; entries for the project's own build output and generated files are placeholders. The [Git ignore files](#git-ignore-files) scan still governs dead or misplaced entries.

`scripts/audit-just-options.py` and its `audit-just-options` justfile recipe stay in the template. The sync runs the audit against each sibling from here; do not copy the script or the recipe into siblings.

`scripts/configure-github.sh` also stays in the template. It detects the repository from the current directory, so run it in place from inside a project (`~/projects/typescript-template/scripts/configure-github.sh`); do not copy it into siblings.

### Ownership

For projects listed by this template, this command owns every managed path above. `project-template` may update the baseline in this template, but it must delegate overlapping paths in TypeScript projects to this command. When the templates intentionally differ, the TypeScript version is authoritative for those projects.

### The rule

Copy the template's config files into the sibling **nearly verbatim**. Only two things are allowed to differ:

- **Placeholders** — project `name`, `version`, `description`, the application's own dependencies and `justfile` recipes, per-project ignore lists, and `pnpm-workspace.yaml` `allowBuilds` entries (each is a per-project security decision — never copy one in without checking the sibling's dependency tree).
- **Blocks labelled `TEMPLATE-SPECIFIC`** — these exist only because the template has no application source (e.g. the `ignoreDependencies` block in `.fallowrc.jsonc`). Drop them from siblings.

Everything else — tool versions, hooks, workflows, lint and tool config — is meant to be identical. When in doubt, copy it.

A sibling not yet on Vite+ needs two prerequisite tasks before any others: add `vite-plus` as a project devDependency (never a global mise `npm:vite-plus` entry), then run `pnpm exec vp migrate`.

## Cloudflare deploys

The template deploys nothing, so there is no file to copy. A sibling that deploys a Worker with Wrangler moves to `cf`, Cloudflare's CLI, with the Vite plugin 2. `~/projects/outlinedb` is the finished example: `packages/web/cloudflare.config.ts`, its `cf-*` justfile recipes, and the `deploy` job in `.github/workflows/push.yml`.

Create one task per sibling with a `wrangler.*` file and no `cloudflare.config.ts`, naming the traps below that apply to it. Do not create a task, and report why, when:

- The Wrangler file has `pages_build_output_dir`. `cf` has no command that deploys to Cloudflare Pages; the site would first have to become a Worker.
- A dependency needs version 1 of `@cloudflare/vite-plugin`. Check `npm view <package>@latest peerDependencies`; `rwsdk` 1.7.8 does.
- The site is not built by Vite. This path is only proven with Vite.

### Migrating

- Pin exact versions of `cf` and `@cloudflare/vite-plugin` that pass the version policy. 1.4.0 and 2.2.3 are proven together.
- Start from a clean worktree, on a branch, and run `pnpm dlx cf@<version> migrate`. Trust the files it writes, not `--dry-run`: the preview prints a generic config that leaves out the Worker's bindings. It exits 1 while follow-up items remain.
- `cf migrate` never sees flags passed to `wrangler deploy`. Move each `--domain` into `domains` in `cloudflare.config.ts`. Set `workersDev` and `previewUrls` to match what the Worker serves today.
- Keep `compatibilityDate` and every binding as they were. Compare `.cloudflare/output/v1/workers/default/worker.config.json` with the old Wrangler file line by line.
- Replace the caret ranges it adds with exact pins, and run `oxfmt-next-line` on the files it touches. Drop the duplicate `node_modules/` line it adds to `.gitignore`.
- Add `cloudflare.config.ts` to `entry` in `.fallowrc.jsonc`, or Fallow reports it as unused.
- Remove `wrangler` and the Wrangler file once nothing calls them.

### Traps

- **Durable Objects are one-way.** Once a Worker deploys with `exports`, later deploys cannot go back to `migrations`. Check that every live class appears with the storage it was created with, and that each deleted class has `state: "deleted"`. Say this in the task, and get the user's approval before the first deploy.
- **The build moves** from `dist/` to `.cloudflare/output/v1/workers/default/`, with the site under `assets/`. Fix tests and scripts that read `dist/`.
- **Vite plugins now run for the Worker build too.** A plugin that expects `index.html`, such as `serviceWorker()`, needs `applyToEnvironment: ({name}) => name === "client"`.
- **Undeclared local variables are ignored.** `.dev.vars` only fills names declared with `bindings.secret()`, and does not override `bindings.text()`. Declare a secret only if it is set in production, because `secret()` marks it as required.
- **Test settings must stay out of the deployed build.** Browser tests that ran `wrangler dev --var` copy `.cloudflare/output` to a temporary folder, add the test values to the copy's `worker.config.json`, and serve it with `vp preview <copy> --config <root>/vite.config.ts`. A site with no Worker code only needs `vp preview`.
- **`cf d1 migrations apply` writes to production unless given `--local`**, the opposite of Wrangler. It takes the database ID, plus `--dir` for the migrations folder. For tests, `--persist-to <copy>/.cloudflare/state`.
- **`cf` has its own login.** A local deploy needs `cf auth login` once. CI keeps using `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`.

### Deploy job

```yaml
- uses: actions/upload-artifact@<template ref>
  with:
    name: worker
    path: .cloudflare/output
    include-hidden-files: true
```

Without `include-hidden-files`, the upload skips `.cloudflare` because its name starts with a dot. The deploy job downloads the artifact to the same path, applies D1 migrations if there are any, then runs `node_modules/.bin/cf deploy --prebuilt --no-provision` with `CF_SEND_TELEMETRY: "false"`. `--prebuilt` deploys the exact files the tests ran against, and `--no-provision` stops a mistyped binding from creating a new resource.

Before deploying, the build, unit tests, browser tests, Fallow and `cf deploy --prebuilt --no-provision --dry-run` must pass, and the dry run must list every binding.

## GitHub Action refs

When a sync changes an action's ref in a managed workflow, bump every other reference to that action in the sibling too. Search for `uses:` of the same `owner/repo` (any subpath, such as `owner/repo/subdir`) across `.github/workflows/*.yml` and `.github/actions/**/action.yml`, including files the template does not manage, and set each one to the same commit SHA and trailing version comment as the template. A project must never pin one action to two refs.

The generated task lists every file to bump, and the report names each file bumped outside the managed workflows.

## mise-action cache input

`jdx/mise-action` caches by default, so `cache: true` does nothing. When syncing workflows into a sibling, remove `cache: true` from every `jdx/mise-action` step, and drop the step's `with:` key if it becomes empty.

Never remove or change `cache: false`. Siblings set it on publish, deploy, and release jobs to satisfy zizmor's cache-poisoning rule; it is a deliberate placeholder, not drift.

## Runtime process naming

In addition to the managed config files, sync recognizable names for each project's long-running Node processes. The template sets this in `vite.config.ts`:

```ts
process.title = "typescript-template";
```

For each sibling, inventory its Node startup entrypoints: Vite dev/preview config, servers, bots, and workers. Set `process.title` early in the process that does the work, before starting its main loop. Use the unscoped `package.json` project name instead of `typescript-template`; add a role suffix when a project has multiple long-running processes, such as `example-app-worker`. Preserve an existing recognizable project-specific title, such as `example-app-bot`.

This sync owns only the process-title assignment in those entrypoints, not the surrounding application code or the `vite.config.ts` options outside the managed blocks above. Do not add it to browser entrypoints or shared library modules. Projects without a Node runtime entrypoint are not applicable; do not invent an application entrypoint for them.

Include these entrypoints in the sync inventory and coverage check. For each missing, generic, or leftover template title, create a task naming the exact file and intended title, using the same Source marker and deduplication rules as managed-file tasks. Verify the name on a safe dev or diagnostic launch with `ps` or Activity Monitor; note that an already-running process needs a restart to load the change. Do not start or restart production services just to verify a title.

## Version policy

@.claude/includes/sync-version-policy.md

Also check npm-managed tooling with `npm outdated` (and `vp` where applicable).

## Projects

`$ARGUMENTS` is a project name, `all`, or empty (treated as `all`).

@.claude/includes/sync-project-list.md

## Stale and conflicting tool configs

@.claude/includes/sync-stale-configs.md

Suspect configs for this template's toolchain:

- **Formatting (template uses [oxfmt-next-line](https://www.npmjs.com/package/oxfmt-next-line), an oxfmt fork with next-line braces, configured in `.oxfmtrc.json`):** a `fmt` block in `vite.config.ts`, `vp fmt` in scripts or hooks, `.prettierrc*` (`.prettierrc`, `.prettierrc.json`, `.prettierrc.json5`, `.prettierrc.yaml`, `.prettierrc.js`, …), `.prettierignore`, `prettier.config.*`, a `prettier` key in `package.json`, `.editorconfig` rules that contradict oxfmt.
- **Linting (template uses oxlint):** `biome.json`, `biome.jsonc`, `.eslintrc*`, `eslint.config.*`, `.eslintignore`, `tslint.json`.
- **General:** any other dot-config, `package.json` script, devDependency, or pre-commit hook referencing a tool the template has dropped.

## Git ignore files

@.claude/includes/sync-gitignore.md

## Default git test

@.claude/includes/sync-git-test.md

## Just recipe options

@.claude/includes/sync-just-options.md

## Workflow

- **Refresh the template.** Check for newer tool versions (`mise ls-remote`, `npm outdated`) and update the template first if it is behind.
- **Pull from siblings.** If a sibling has something newer or better than the template, ask the user, update the template, then propagate.
- **Scan for stale configs.** For each sibling, run the stale-config scan above before generating tooling tasks. Alert on findings; do not delete.
- **Scan ignore files.** For each project, run the `.gitignore` / `.git/info/exclude` scan above. Promote per-clone excludes every peer needs; question only hand-added dead entries. Alert on findings; do not edit either file.
- **Audit recipe options.** Run the shared `just` option audit against each project and create one project-scoped task for every failure.
- **Generate tasks.** For each sibling, compare against the template and audit runtime process naming. Write tasks into its `.llm/todo.md` for each out-of-sync managed file and Node entrypoint that needs a recognizable process title.

## Creating tasks

@.claude/includes/sync-task-dedup.md

Marker for this template: `Source: ~/projects/typescript-template`

### Task templates

**Sync a managed file:**

```
Sync .pre-commit-config.yaml with the template
  Match ~/projects/typescript-template/.pre-commit-config.yaml.
  Keep project-specific excludes.
  Source: ~/projects/typescript-template
```

Tasks with prerequisites (anything depending on `vp migrate`) must say so.

## Report

@.claude/includes/sync-report.md
