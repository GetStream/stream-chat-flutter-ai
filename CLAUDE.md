# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Overview

This repository's main package is `stream_chat_flutter_ai` — Flutter UI components
for LLM-driven chat: streaming markdown text, typing indicators, code blocks, charts, an AI
composer, and speech-to-text input.

**The package has no dependency on `stream_chat`, `stream_chat_flutter`, or any other Stream Chat
or backend package, by design.** Every widget operates on plain strings, callbacks and controllers.
Do not add a Stream Chat dependency — that would change the package's core premise. If a task seems
to need one, raise it rather than doing it.

It **is** built on Stream's design system,
[`stream_core_flutter`](https://github.com/GetStream/stream-core-flutter). That package depends on
`stream_core`, Stream's networking core (dio HTTP, WebSockets, JWT through jose). The AI packages may use
`stream_core`'s pure-Dart utilities, such as `normalizeStringForSort`, and nothing that makes requests,
opens a socket or handles tokens. Defaults come from `StreamTheme` tokens (`context.streamColorScheme`,
`context.streamTextTheme`, `context.streamSpacing`, `context.streamRadius`, `context.streamIcons`),
not Material's `ColorScheme`/`TextTheme`; buttons, sheets, list tiles, spinners and most icons are core's
components (`StreamButton`, `StreamSheetHeader`, `StreamListTile`, `StreamLoadingSpinner`,
`StreamIcons`, …) rather than Material ones; and replaceable components register with core's
`StreamComponentFactory` through `streamAIComponentBuilders(...)`, keyed by props type. Import
`package:stream_core_flutter/core.dart` (`chat.dart` only where a chat-only component such as
`StreamMessageComposerMediaAttachment` is used). The barrel re-exports a `show` allowlist from core
(theme, tokens, factory types), not the whole of it. Its constraint must overlap the one `stream_chat_flutter`
uses, so a core minor bump is released in step with chat.

A second package, `stream_chat_flutter_ai_a2ui`, is the A2UI renderer
plugin for the core package's generative UI. It uses only the core package's public API, and hides
`a2ui_core` (the A2UI protocol library) inside `lib/src/core/`: no other file imports it, and no
`a2ui_core` type appears in its API, so the protocol library can be replaced. The same holds for
`json_schema_builder`, the schema library `a2ui_core`'s catalogs are written in.

A third package, `stream_chat_flutter_ai_openui`, is the OpenUI renderer
plugin for the core package's generative UI. It uses only the core package's public API, and keeps its own port of
OpenUI Lang (the parser, and later the evaluator and runtime) private inside `lib/src/core/`: code outside
`lib/src/core/` imports only the files at its top level, so the port can be replaced.

The Stream Chat SDK itself lives in the separate
[GetStream/stream-chat-flutter](https://github.com/GetStream/stream-chat-flutter) repo, and
backend-connected samples live in
[GetStream/chat-ai-samples](https://github.com/GetStream/chat-ai-samples). Neither is vendored here.

## Public repository

This repository is public. Every commit, and every pull request, even a closed one, can be read by anyone, and removing content once it was pushed needs GitHub Support. Never add details of Stream's private backend or internal tooling, in code, docs, scripts, agent instructions or skills:
- database names, schemas, tables and columns;
- service names, ports, topology and internal hostnames;
- names, paths and layout of private repositories, and their binaries and flags;
- internal environment variables, feature flags, test profiles and credentials;
- logs, configs or command output from those systems.

The public API, as the SDK uses it, is fine. Tooling and agent skills that need backend internals, such as running the backend locally, belong in a private repository. If a change needs such details, stop and ask instead of committing them.

## Repository layout

This is a [Melos 8](https://melos.invertase.dev) monorepo built on
[Dart pub workspaces](https://dart.dev/tools/pub/workspaces).

```
pubspec.yaml                                 # workspace root: `workspace:` member list + `melos:` config
analysis_options.yaml                        # lint + formatter config for every member
packages/stream_chat_flutter_ai/             # the core published package
packages/stream_chat_flutter_ai/example      # showcase app, publish_to: none
packages/stream_chat_flutter_ai_a2ui/        # the A2UI renderer plugin
packages/stream_chat_flutter_ai_a2ui/example # A2UI component gallery, publish_to: none
packages/stream_chat_flutter_ai_a2ui_conformance/ # A2UI conformance suites (tests only), publish_to: none
packages/stream_chat_flutter_ai_openui/      # the OpenUI renderer plugin
packages/stream_chat_flutter_ai_openui/example # OpenUI conversation and program gallery, publish_to: none
packages/stream_chat_flutter_ai_openui_conformance/ # OpenUI conformance suites (tests only), publish_to: none
```

Each generative UI package keeps its conformance suites in a private `<package>_conformance` package, so they
don't ship to pub.dev: A2UI's reach the adapter through `lib/src/core/a2ui_test_interface.dart`, OpenUI's reach
the core through `lib/src/core/openui_test_interface.dart`. These rules hold for both, and for any AI UI package
added later:

1. **No conformance in the production package.** Its `test/` holds no conformance data, cases or inputs (vendored
   specs, fixtures, generated reference outputs) and no conformance harness; unit tests use the package's own
   libraries and programs.
2. **Conformance only in the `_conformance` package.** It holds the conformance suites, their data and their
   harness, and no other tests.
3. **The test interface is the conformance package's way in.** `<package>_test_interface.dart` is the one file in
   `lib/` allowed to hold test-only code (see [Code style](#code-style)).

The packages are versioned in lockstep — see [Releasing](#releasing). The CI and release tooling
treat every `packages/*/` whose pubspec isn't `publish_to: none` as publishable.

Consequences worth remembering:

- There is **no `melos.yaml`** — Melos 7 removed it in favour of the `melos:` key in the root
  `pubspec.yaml`. (The `stream-chat-flutter` repo is still on Melos 6 and *does* have one, so don't
  copy its layout over.)
- Every member declares `resolution: workspace`. This is fine to publish — pub.dev accepts it.
- There is exactly **one `pubspec.lock`** and one `.dart_tool/package_config.json`, both at the
  root. A lockfile inside a package directory is stale; delete it.
- Adding a package means adding its path to the root `workspace:` list (pub requires explicit
  paths — globs don't work there).

## Common commands

```bash
melos bootstrap          # resolve the workspace (equivalent of flutter pub get)
melos run analyze        # dart analyze --fatal-infos . — covers all members in one pass
melos run format         # dart format --set-exit-if-changed .
melos run lint:all       # analyze + format
melos run test:all       # flutter test --coverage
melos run lint:pub       # flutter pub publish -n (skips the example, which is private)
melos run update:goldens # regenerate golden files
melos run release:pub    # flutter pub publish -f — CI only (release_publish), never run locally
```

`melos run analyze` is a single root `dart analyze`, not a per-package loop — that works because
pub workspaces give the analyzer one resolution for the whole tree.

## Dependency versions

Dependency versions and SDK constraints are managed centrally under `melos.command.bootstrap` in
the root `pubspec.yaml`. **Don't hand-edit versions in a package's `pubspec.yaml`** — change the
root and run `melos bootstrap`. When adding a genuinely new dependency, add it to both the
package's `pubspec.yaml` and the root list.

## Golden tests

Alchemist keeps two golden sets (see
`packages/stream_chat_flutter_ai/test/flutter_test_config.dart`, which switches on the `CI` /
`GITHUB_ACTIONS` env vars):

- `goldens/macos/` — real text, used for local runs. **Untracked** (see `.gitignore`). Regenerate
  with `melos run update:goldens`.
- `goldens/ci/` — text obscured into rectangles for host stability. **Committed**, and what CI
  compares against. These must be rendered on a Linux runner, so never generate them locally — run
  the `update_goldens` workflow (`workflow_dispatch`) on the branch and it commits them back.

To see what CI will see: `CI=true melos run test:all`.

## CI

`.github/workflows/stream_flutter_ai_workflow.yml` is the main workflow — a `gate` job (stream-core-flutter's
reusable `detect_changes.yml`) feeding `analyze`, `format` and `test`. Jobs are skipped by their `if:` rather
than `on.paths`, so skipped jobs still report success to branch protection, and they still run when the gate
fails.

Other workflows: `legacy_version_analyze` / `beta_version_analyze` (the minimum supported Flutter, 3.44.0, and beta,
sharing `.github/actions/package_analysis`), `pr_title` (conventional-commit enforcement),
`update_goldens` (manual), and the two release workflows below.

The `GetStream` organization's IP allow list refuses every GitHub API call made with a token from GitHub's standard
runners, reads included, and pushes with git. Checking out and OIDC (Codecov) work there. So jobs that only check
out, build and test run on `ubuntu-latest`; jobs that call the API or push run on the static-IP group
(`github-public-amd64`), billed per minute, and stay small. `update_goldens` renders on `ubuntu-latest` and commits
through stream-core-flutter's reusable `commit_artifact.yml`. Every action is pinned to a commit SHA with its version in
a comment, which Dependabot keeps current.

## Releasing

Releases follow the same flow as `stream-chat-flutter` and `stream-feeds-flutter`. The published packages
(`stream_chat_flutter_ai`, `stream_chat_flutter_ai_a2ui` and `stream_chat_flutter_ai_openui`) are released
**in lockstep**: they always share one `version:`, one `v<version>` tag publishes all of them, and the OpenUI and
A2UI packages depend on `stream_chat_flutter_ai: ^<version>`, which lives in the root `melos.command.bootstrap` list
like every other constraint and is copied into the packages by `melos bootstrap`.
Until its first release PR drops `publish_to: none`, a package is private and the release tooling skips it.

1. `/release-pr <version>` (`.claude/skills/release-pr/SKILL.md`) bumps every publishable package's version and the
   lockstep constraint, promotes `## Upcoming` to `## <version>` in every publishable CHANGELOG and opens a
   `chore(repo): release v<version>` PR.
2. The PR is **squash-merged**, so that title becomes the tip commit on `main`.
3. `release_tag.yml` reads `v<version>` from that commit, checks it matches every publishable pubspec
   (`.github/workflows/scripts/verify-release-versions.sh`) and isn't tagged yet, and pushes the tag with
   a `stream-flutter-ci-bot` app token (a `GITHUB_TOKEN` push wouldn't trigger the next workflow).
4. `release_publish.yml` runs on the tag in the `pub.dev` environment, which waits for a `flutter-developers`
   approval, then publishes over pub.dev OIDC — core first, since the OpenUI and
   A2UI uploads need core `<version>` on pub.dev — and creates the GitHub Release.

Nobody's pub.dev account publishes — pub.dev trusts this repo's tag pushes instead. That needs one-time
setup outside git: automated publishing enabled on **each** package's pub.dev admin page (repository
`GetStream/stream-chat-flutter-ai`, tag pattern `v{{version}}`, "Require GitHub Actions environment" set to `pub.dev`,
manual publishing off), plus the `stream-flutter-ci-bot` app's `FLUTTER_CI_BOT_CLIENT_ID` org variable and
`FLUTTER_CI_BOT_PRIVATE_KEY` org secret. Any `v*` tag push publishes from that ref's workflow, so a tag ruleset limiting
`refs/tags/v*` to the app (as its bypass actor) is worth adding too. pub.dev can't create a package through automated publishing,
so a new package's first version is uploaded by hand by a publisher member before its admin page offers the
setting; a release tag after that skips it if that version is already live.

Running `release_publish` manually (`workflow_dispatch`) is a dry run: it validates every publishable package but
skips the publish and the GitHub Release. Below `1.0.0` a breaking release bumps the minor version
(`0.1.0` → `0.2.0`), and a feature or fix release the patch. Versions are always `X.Y.Z` — the
workflows can't tag or publish a `+build` version.

## Code style

- Lint rules live in the root `analysis_options.yaml`; `--fatal-infos` means infos fail the build.
- Formatter is configured there too: `page_width: 120`, `trailing_commas: preserve`.
- `public_member_api_docs` is on for the package — every public member needs a doc comment. The
  example app opts out via its own `analysis_options.yaml`.
- Imports inside `lib/` use `package:stream_chat_flutter_ai/...` (`always_use_package_imports`),
  not relative paths.
- New public widgets get exported from `lib/stream_chat_flutter_ai.dart`.
- Customers should `implement` `AITranslations` and `A2UITranslations`, not extend
  `DefaultAITranslations` or `DefaultA2UITranslations`, so a new string shows up as a compile error.
  Adding a string still isn't a breaking change: list it under `✅ Added`, not `💥 Breaking`.
- **No test-only code in production classes.** Test-only code exists only to set up a test or to make an
  assertion: a counter only assertions read, a debug constructor only tests call. It belongs in the test package;
  needing it means the class under test isn't architected properly, so change its design instead. Code that is only
  *exercised* by tests is not test-only: an API production doesn't call yet, a setting production leaves at its
  default, a convenience factory, an injectable dependency (a timer, a logger) tests can swap. `@visibleForTesting`
  is fine on a member production itself uses that is public only so tests can reach it. The one exception is a
  generative UI package's `<package>_test_interface.dart`.
- **Don't keep tests that count internal work**, such as how many times text is re-read or a node rebuilt. Such a
  test can be written temporarily to verify an optimisation while it is being built, but it has no value outside
  that PR, so it isn't committed.

## PR & commit conventions

PR titles are enforced as `<type>(<scope>): <description>` with a required scope from:
`ai`, `a2ui`, `openui`, `repo`, `docs`, `deps`. A PR scoped `ai` must also update
`packages/stream_chat_flutter_ai/CHANGELOG.md`, one scoped `a2ui`
`packages/stream_chat_flutter_ai_a2ui/CHANGELOG.md`, and one scoped `openui`
`packages/stream_chat_flutter_ai_openui/CHANGELOG.md` — CI checks this. Changelog entries go under the
existing emoji headings: `💥 Breaking` (first, one line per breaking change), `✅ Added`, `🔄 Changed`,
`🐞 Fixed`, `🚀 Performance`.
