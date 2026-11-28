## Language

- Always communicate and write explanations strictly in Russian.
- Keep code, terminal commands, and technical terms in English, unless asked to translate.

## PhpStorm MCP: prefer IDE tools over shell and ad-hoc scripts

A `phpstorm` MCP server is configured (`opencode.json`). Its tools operate on the IDE's
resolved code model (PSI), so they are more precise and cheaper than text search, shell
pipelines or throwaway scripts. **Prefer them by default; reach for the shell only for the
Vite+/Nuxt toolchain and git operations.**

### Use MCP instead of shell/scripts

| Task                                        | Do this                                                                  | Do not do this                                       |
| ------------------------------------------- | ------------------------------------------------------------------------ | ---------------------------------------------------- |
| List a directory                            | `list_directory_tree`                                                    | `ls`, `find`, `tree`, a listing script               |
| Read a file (incl. deps / jar / decompiled) | `read_file` (`offset`/`limit`, ≤5000 lines)                              | `cat`, `head`, `sed -n`, `bat`                       |
| Find text / path / symbol                   | `search_text`, `search_regex`, `search_file`, `search_symbol`            | `grep`, `rg`, `fd`, glob loops                       |
| Understand dependencies / call flow         | `analyze_calls` (`INCOMING_CALLS` / `OUTGOING_CALLS`), `get_symbol_info` | Find-usages-by-grep, import-scanning scripts         |
| Structural code search                      | `search_structural` + `get_structural_patterns`                          | hand-written regex / AST / codemod scripts           |
| Rename a symbol                             | `rename_refactoring` (`preview: true` first)                             | `sed`, multi-file string replacement, per-file edits |
| Lint / find problems                        | `lint_files` (batch), `get_inspections`, `get_file_problems`             | writing one-off checkers                             |
| Fix a reported problem                      | `apply_quick_fix` (uses the fix from `get_inspections`)                  | manual patching of a known inspection                |
| Fix imports                                 | `optimize_imports`                                                       | import cleanup by hand or script                     |
| Project / dependency questions              | `get_project_modules`, `get_project_dependencies`                        | parsing `package.json` with a script                 |
| Repo status                                 | `git_status`, `get_changelists`                                          | `git status` / `git diff --name-only` for a summary  |
| Show work to the user                       | `open_file_in_editor`, `get_all_open_file_paths`                         | printing whole files to the chat                     |

Never create a helper script (`.mjs`, `.ts`, `scripts/*`) to search, rewrite, rename, lint or
inspect project code — the IDE tools above already do it against resolved types. Scripts are
for product code the task actually asks for.

### Keep the CLI for what the IDE does not own

- Build, dev server, format, lint-as-CI, typecheck and tests stay CLI: `vp check`, `vp lint`,
  `vp fmt`, `vp test`, `nuxt prepare`, `bun run dev|build|ci` (see Commands below).
  `lint_files`/`get_inspections` **supplement** `vp check`, they do not replace it — still run
  `vp check` and `vp test` before reporting work as done.
- `execute_terminal_command` only when the IDE's terminal environment matters (its PATH,
  env vars, a session already running there). Otherwise use the normal shell tool.
- Git commits/staging stay `git`; use changelists for grouping, not for committing.

### Changelists (isolate agent work)

1. `create_changelist` with a task-descriptive name and `activate: true`; remember
   `previousActiveChangeList` from the result.
2. `move_changes_to_changelist` to group edits that already happened.
3. At the end, `set_active_changelist` with the saved previous name to restore it.
   Never `delete_changelist` on a changelist you did not create in this session.

### Tooling details

- Lines and columns are **1-based** in every phpstorm tool (`read_file` output is numbered too).
- `read_file` default limit is 2000 lines; ask for at most 5000 and page with `offset`.
- `lint_files` may return `timedOut: true` entries or `more: true` — the batch is incomplete, re-run it in smaller chunks.
- `search_symbol` defaults to project symbols; retry with `search_structural`/`search_regex` or widen paths before assuming code does not exist.
- `execute_tool` is the generic IDE invoker (e.g. run configurations); `search_ide_actions` → `invoke_ide_action` for IDE commands.
- Skip PHP/SQL-specific tools in this repo: `xdebug_*`, `laravel_idea_*`, `get_php_project_config`, `get_composer_dependencies`, and all `*_database_*` / `execute_sql_query` tools.
- If the IDE is closed the server is unreachable (`http://127.0.0.1:64442/stream`): fall back to the built-in `read`/`grep`/`glob` tools and say so instead of retrying repeatedly.

<!--VITE PLUS START-->

# Using Vite+, the Unified Toolchain for the Web

This project is using Vite+, a unified toolchain built on top of Vite, Rolldown, Vitest, tsdown, Oxlint, Oxfmt, and Vite Task. Vite+ wraps runtime management, package management, and frontend tooling in a single global CLI called `vp`. Vite+ is distinct from Vite, and it invokes Vite through `vp dev` and `vp build`. Run `vp help` to print a list of commands and `vp <command> --help` for information about a specific command.

Docs are local at `node_modules/vite-plus/docs` or online at https://viteplus.dev/guide/.

## Built-in Commands vs Scripts

`vp <name>` runs a built-in command. `vp run <name>` runs a `package.json` script or a `vite.config.ts` task. Scripts cannot overwrite built-ins, so `vp dev` and `vp run dev` may do different things. Check `package.json` and `vite.config.ts` first, and run `vp run <name>` when the project defines a script or task with that name.

## Running Scripts

Run TypeScript and JavaScript files with `vpx <file>`, for example `vpx ./scripts/seed.ts --dry-run`. It handles enums, decorators, JSX, and tsconfig `paths`, so do not add `tsx` or `ts-node` to run scripts. `vpx --watch <file>` reruns the file when a file it uses changes, in place of `tsx watch`. `vp node <file>` runs plain Node.js.

## Tool Versions

Run `vp toolchain` to show versions and relationships in the active Vite+
release. Add a tool name to select part of the graph. For example, run
`vp toolchain vite`. Use `--global` to ignore the local `vite-plus` package. Use
`vp why <package>` to show the package-manager dependency graph.

## Review Checklist

- [ ] Run `vp install` after pulling remote changes and before getting started.
- [ ] Run `vp check` and `vp test` to format, lint, type check and test changes.
- [ ] Check if there are `vite.config.ts` tasks or `package.json` scripts necessary for validation, run via `vp run <script>`.
- [ ] If setup, runtime, or package-manager behavior looks wrong, run `vp env doctor` and include its output when asking for help.

<!--VITE PLUS END-->

# Nuxt 4.5 Application

Этот репозиторий — шаблон проекта: новые приложения разворачиваются одной командой
`bun create nuxt <app> --template github:Semdevmaster/nuxt-custom-starter` (подробности — в `README.md`).

Nuxt owns **dev**, **build**, and **runtime**. Vite+ owns **lint**, **format**, **typecheck**, **test**, and **task orchestration**.

- **Nuxt**: `^4.7.0` with `future.compatibilityVersion: 5` (Vite Environment API + Nuxt 5 defaults).
- **TypeScript**: `^7` (typecheck via Vite+ / tsgolint).
- **Package manager**: Bun (`devEngines.packageManager`).
- **Nitro preset**: `bun`.
- **App code**: `app/`.
- **Server routes**: `server/` (Nitro API).

## Config split

| File             | Responsibility                                                                 |
| ---------------- | ------------------------------------------------------------------------------ |
| `nuxt.config.ts` | Nuxt/Nitro: `future.compatibilityVersion`, `compatibilityDate`, `nitro.preset` |
| `vite.config.ts` | Vite+ only: Oxlint, Oxfmt, Vitest, `run.tasks` — **required** by Vite+         |
| `tsconfig.json`  | Project references to `.nuxt/tsconfig.*.json` — do not edit paths by hand      |

Do **not** put Oxlint/Oxfmt in `oxlint.config.ts` / `.oxlintrc.json`. Do **not** put Vite+ `lint`/`fmt` under `nuxt.config` `vite` — Vite+ does not read that key ([discussion](https://github.com/nuxt/nuxt/discussions/34857)).

`nuxt dev` may warn that `vite.config.ts` is unsupported; that is expected. Nuxt ignores it for the builder; Vite+ uses it for tooling.

## TypeScript & checking

- Types are generated in `.nuxt/` via `nuxt prepare` (`postinstall`).
- **Typecheck** runs through Vite+ (`vp check` / `lint.options.typeCheck`) via tsgolint (TypeScript Go), not `vue-tsc` / `nuxt typecheck`.
- `vue-tsc` is intentionally omitted: it needs the classic TS API and is not ready for TypeScript 7 alone.

## Linting (Oxlint via Vite+)

- Rules live in `vite.config.ts` → `lint`.
- Nuxt-specific rules use `@nuxt/eslint-plugin` as an Oxlint JS plugin (`lint.jsPlugins`, prefix `nuxt/`).
- Peer `eslint` is required for that JS plugin runtime (not a separate ESLint runner).
- Scoped Nuxt rules: `nuxt/no-page-meta-runtime-values` → `app/pages/**`; config-order / `test` key → `nuxt.config.*`.
- Oxlint covers `<script>` in SFCs; templates are not fully linted yet.

## Commands

| Script                        | Action                                           |
| ----------------------------- | ------------------------------------------------ |
| `bun run dev`                 | `nuxt dev`                                       |
| `bun run build`               | `nuxt build`                                     |
| `bun run check` / `check:fix` | `vp check` — Oxfmt + Oxlint + typecheck          |
| `bun run lint` / `lint:fix`   | `vp lint`                                        |
| `bun run fmt`                 | `vp fmt`                                         |
| `bun run test`                | `vp test`                                        |
| `bun run typecheck`           | `vp check --no-fmt`                              |
| `bun run validate`            | `nuxt prepare` → `vp check`                      |
| `bun run ci`                  | validate + `nuxt build` (cached via Vite+ tasks) |

## Agent skills (skills CLI + npm packages)

Project skills live in `.agents/skills/` (git-ignored) and are **symlinks into `node_modules`**, not
hand-maintained or IDE-plugin copies. `modern-web-guidance` is a regular `devDependency`; the `skills`
CLI links its `skills/<name>` folder into `.agents/skills/` and records it in `skills-lock.json`
(commit that file).

| Script                  | Action                                                                          |
| ----------------------- | ------------------------------------------------------------------------------- |
| `bun run skills:sync`   | `skills experimental_sync -y` — relink packaged skills into `.agents/skills/`   |
| `bun run skills:list`   | `skills list`                                                                   |
| `bun run skills:check`  | `skills check` (only meaningful for git-sourced skills)                         |
| `bun run skills:update` | `vp up modern-web-guidance` → sync — bump the skill through the package manager |

- Updates come from the package manager: bump `modern-web-guidance` and the symlinked skill changes with
  it. Never edit files under `.agents/skills/**` — they are the package's files, relinked on every sync.
- `prepare` runs the sync after `vp install`, so a fresh clone is wired up automatically.
- `--include modern-web-guidance#modern-web-guidance` is deliberate: the same package also ships a
  `chrome-extensions` skill that is not installed here. Drop the filter to install all skills of a package.
- Invoke the skill's CLI through the local dependency, **not `npx`**: in this repo the Vite+ `npx`/`bunx`
  shim aborts with `EBADDEVENGINES` (`devEngines` pins `bun`).

  ```sh
  vp exec modern-web-guidance search "<2-5 word English query>"
  vp exec modern-web-guidance retrieve "<guide-id>"
  ```

## Generated / ignored

Do not commit: `.nuxt/`, `.output/`, `node_modules/`, `dist/`, `.agents/` (skill symlinks, regenerated
by `bun run skills:sync`).
