# Run Script

Every repo has an executable `./run` at its root with the same task names, so a person or an agent can set up, start, build and test any project without reading it first.

## Rules for agents
- The standard tasks, with exactly these names: `setup` installs the pinned tools and dependencies and registers the git hooks, and is safe to run again. `dev` starts the app locally. `build` produces what ships. `test` formats and fixes, lints, then runs the unit tests. `verify` is the done-check: check-only lint, build, every test. `./run` alone, or `./run help`, lists the tasks.
- A standard task that cannot apply, such as `dev` in a library, exits 1 with one line saying why.
- A suite too slow for the pre-push hook, such as macOS e2e or a DMG build, gets its own task (`./run e2e`) that `CLAUDE.md`'s done-check names (`quality-gates.md`). `verify` runs everything else.
- Keep `./run` thin. Each task calls the stack's own tool (`pnpm run test`, `./gradlew check`, `swift test`); build logic stays in `package.json`, Gradle or the build script that `./run` calls.
- `verify` is the one entry point for checks: the pre-push hook and CI call `./run verify`, never the tools directly. With `CI` set, it only checks and never rewrites (`quality-gates.md`).
- Put project-specific tasks, such as `mocks` or `deploy`, after the standard ones in `help`.
- Write it in Bash with `set -euo pipefail`, make it work from any directory, and keep it `shellcheck`-clean.
- `CLAUDE.md` and the README list `./run` tasks, not the commands behind them.

## Deviate when
A repo has nothing to set up, build or run, such as a docs-only or config repo: it has no `./run`.

## Smells
`./run serve` or `./run check` instead of the standard names, a `build.sh`, `test.sh` or `Makefile` beside `./run`, CI that calls `pnpm test` or `./gradlew` directly, build steps written out inside `./run`.

## Template
```bash
#!/usr/bin/env bash
# Project tasks: ./run <task>
#
#   setup    install pinned tools and dependencies, enable git hooks
#   dev      start the app locally
#   build    build what ships
#   test     format and fix, lint, unit tests
#   verify   the done-check: check-only lint, build, all tests (pre-push and CI)
set -euo pipefail
cd "$(dirname "$0")"

task="${1:-help}"
[ $# -gt 0 ] && shift

case "$task" in
  setup) pnpm install ;;
  dev) pnpm run dev "$@" ;;
  build) pnpm run build "$@" ;;
  test) pnpm run test "$@" ;;
  verify) pnpm run lint && pnpm run build && pnpm run test:e2e ;;
  help) sed -n '2,8p' "$0" | sed 's/^# \{0,1\}//' ;;
  *) echo "unknown task: $task" >&2; "$0" help >&2; exit 2 ;;
esac
```

| Task | pnpm | Gradle | SwiftPM app |
|---|---|---|---|
| `setup` | `pnpm install` (Husky's `prepare` adds the hooks) | `git config core.hooksPath .githooks` | `git config core.hooksPath .githooks` |
| `dev` | `pnpm run dev` | `./gradlew bootRun` | build the `.app`, then `open` it |
| `build` | `pnpm run build` | `./gradlew assemble` | the committed bundle script (`macos-native.md`) |
| `test` | `pnpm run test` | `./gradlew spotlessApply test` | `swift format --in-place`, `swift format lint --strict`, `swift test` |
| `verify` | `pnpm run lint`, `pnpm run build`, unit and e2e tests | `./gradlew check` | lint, build the `.app`, `swift test` |
