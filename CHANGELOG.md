# Changelog

All notable changes to `linux-cleanup` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [2.1.3] — 2026-12-24

### Changed

- The README and the npm description no longer open with "Safe", and the scan example says "read-only" instead of
  "risk-free": a scan changes nothing, but a real removal is permanent.
- The README points at the version badge instead of naming a release that had gone out of date.

No cleanup behaviour changed.

## [2.1.2] — 2026-12-24

### Changed

- The npm page's homepage link opens the product website,
  <https://linux-cleanup.aoneahsan.com>, instead of the GitHub README.
- The README on npm and GitHub shows the current logo.

No cleanup behaviour changed. The launcher and the self-test were run on
Node 14.21, 18.20 and 26.14.

## [2.1.1] — 2026-11-22

### Changed

- `--help`, `--version`, the menu's About box and the feedback screen now list the
  website, the manual and the desktop app's download page beside the author's
  contact details.
- The run report's `credits.tool_homepage` is the product website
  (`https://linux-cleanup.aoneahsan.com`) instead of the author's site.
- The npm page carries the README's desktop app and manual links.

### Fixed

- The About box said linux-cleanup makes no network calls. It reads the public
  release record once at start; the box now says so, and it is tall enough for
  every line.

## [2.1.0] — 2026-11-21

### Added

- **`--json-events`** streams versioned local NDJSON for non-interactive
  `--scan` and `--all-safe --yes` runs. A dry run reports proposed paths without
  deleting them. Human output remains on stderr; the stream gives a desktop
  client plan, path, mode-progress, refusal, disk-sample and summary events.
- [Event reference](docs/reference/json-events.md) defines the version 1
  envelope, field meanings and incomplete-run handling.

### Safety

- JSON strings escape control characters in paths. Protected-path refusals
  emit a skip item and an error event. File-level prune events are emitted
  after a successful deletion; dry-run events describe candidates only.
- Personal-file discovery now omits protected roots, including `~/Desktop`,
  which the path guard always refused at deletion time.
- `--yes` now auto-accepts the shared confirmation prompt only in
  `--all-safe`. Other modes keep their interactive decisions.
- Partial downloads are confirmed one file at a time instead of as one batch.
- Index selections such as `1,3,5-7` are split without shell globbing, so a
  stray `*` can no longer expand to file names in the current directory.
- Global-package lookup builds its candidate path from the function's own
  arguments instead of values left in the calling scope.
- The debug-bundle temporary folder is removed once, when its function returns.

### Maintenance

- `yarn lint:bash` now runs ShellCheck at warning level on every script.
- Removed unused variables, including a contact phone number that nothing printed.

---

## [2.0.1] — 2026-11-21

### Changed

- README: an "Available on" table under the badges lists every place linux-cleanup is released, with a link to
  the Get linux-cleanup page. No code changes.

---

## [2.0.0] — 2026-11-10

The rebuild. linux-cleanup is a production project again, and 2.0.0 is its
first release since: everything 1.6.0 did, plus a dry run you can trust and a
way to hear about fixes.

### Added

- **`-n` / `--dry-run`.** Add it to any cleanup mode. The run walks the same
  steps and asks the same questions; every delete, package-manager command,
  `sudo` step, Docker prune and speed fix prints `[dry-run] would …` instead of
  running. Cleanup targets, services and settings are unchanged; a local log
  and update-check state may still be written. No JSON session report is
  written. Settings-only modes (`--install-alias`, `--install-cron`,
  `--doctor`, the reports manager) say they do nothing under a dry run.
- **`--self-test` check 8** puts a probe file through `safe_rm` and the dry-run
  wrapper with the dry run on, and fails if the file is gone.
- **Update notices.** At start the tool reads `release/stable.env` from this
  repository (version, urgency, one-line reason). A **normal** release is
  announced once and required from the next start; an **urgent** one stops an
  older copy at once. Either way it prints the one command that updates the copy
  you are running (npx, global npm, the persistent alias/cron copy, or a git
  clone) and, when you are at a terminal, offers to run it and carry on with the
  same arguments. Offline, or without `curl`/`wget`, it carries on silently.
  `LINUX_CLEANUP_CHANNEL=test` reads `release/test.env` instead.
- **`--refresh-app`** brings the persistent copy in `~/.linux-cleanup/app`
  (used by the alias and the weekly cron) up to the running version.

### Changed

- **Network use.** 1.x made no network calls. 2.0.0 makes one: the GET of the
  public release record above, with no query string or identifier. Nothing about
  your machine or your run is sent; there is still no telemetry or analytics.
  README, `--feedback` and the docs say so.
- `package.json` licence field now reads `MIT`, matching `LICENSE`; `bugs` points
  at GitHub issues. New gates: `lint:bash`, `version:check` (package.json,
  `VERSION`, `lib/common.sh` and `release/stable.env` must agree) and
  `prepublishOnly`.

### Fixed

- The walkthrough counted 11 steps under `--no-report` because the total was
  set before flags were parsed. It now counts 10.

---

## [1.6.0] — 2026-09-18

A speed check, and three defects that made the tool unsafe or useless outside the
machine it was written on.

### Added

- **`--speed` — why is this machine slow?** Measures first: thermal-throttle
  counters with a 2-second live reading, CPU / memory / IO pressure, the heaviest
  processes and boot time. Then it looks for what starts by itself — Docker
  containers with an `always` / `unless-stopped` restart policy, a Docker daemon
  enabled at boot, database / web / VM services enabled at boot, cloud-init on a
  machine that is not a VM, login items, and GNOME Software working in the
  background. Each fix is asked separately, prints its undo command, and deletes
  nothing. Under `-y` it reports and changes nothing. It never starts a Docker
  daemon that is kept on demand. Also in the menu (20), the TUI and the walkthrough.
- **`project-roots.txt` and `personal-roots.txt`** under
  `${XDG_CONFIG_HOME:-~/.config}/linux-cleanup/` — one absolute path per line.
- `--self-test` check 7 reports whether your home directory records access times.

### Fixed

- **Idle detection trusted access times on filesystems that do not record them.**
  On a `noatime` mount a cache read every day keeps the atime of the day it was
  written, so at `-d 30` an in-use Gradle distribution, npx tree or IDE cache
  looked idle and was deleted whole. Every idle-based prune now checks the mount
  and skips it with a warning; `--purge-all` is unchanged. `relatime`, the Linux
  default, is unaffected.
- **`--node-modules` only searched the author's own folders.** The search roots
  were three hardcoded paths, while the docs described a `project-roots.txt` that
  no code read. Roots now come from that file plus the usual code folders that
  exist (`~/code`, `~/projects`, `~/dev`, `~/src`, `~/work`, …), with a first-run
  prompt when none is found. `/`, the whole home directory and credential /
  config directories are refused as roots. `--stale` reads `personal-roots.txt`
  the same way.
- **Under `npx`, `--install-alias` and `--install-cron` pointed into the npx
  cache**, which npm evicts and this tool's own all-safe run prunes. When started
  by the Node launcher the tool now copies itself to `~/.linux-cleanup/app/` and
  points both there — no `node`, `npx` or network needed when cron fires. Entries
  are recognised by marker (`# linux-cleanup tool`, `# linux-cleanup`), so one
  written by an older version is found, repointed and uninstalled.
- **`--cleanup-logs` deleted every log in the directory**, not "this run's log" as
  its help text said. It now removes only the current run's.

### Changed

- The pruning helpers moved from `lib/common.sh` to `lib/prune.sh`; alias and cron
  code moved to `modules/self_install.sh`. No behaviour change.
- Docs corrected where they described features that did not exist: the globals
  audit does not scan your projects, and `--stale` never searched `~/tmp`,
  `~/scratch` or `~/temp`.

**Deprecated:** every release before 1.6.0 carries the `noatime` defect.

---

## [1.5.2] — 2026-09-18

### Fixed

- **`--system` kept no snap rollback.** It removed every disabled snap revision,
  including the copy of an app that was the running version until yesterday's
  refresh. A disabled revision is now removed only once the revision that
  replaced it has been installed for N days (`-d`); newer ones are listed as kept
  rollbacks. `--purge-all` still removes them all.
- **`--node-modules` listed Yarn PnP internals.** `.yarn/unplugged/<pkg>/node_modules`
  directories are part of a Yarn install, not a project's dependencies; the search
  now skips `.yarn` and `.git`. (1.5.1's delete guard already refused them.)

---

## [1.5.1] — 2026-09-18

Completes 1.5.0's fix. The whole-unit rule it introduced for Gradle and Android
Studio applies to every cache built from extracted package directories.

### Fixed

- **Package caches are pruned in whole entries, never file by file.** A file-level
  prune inside the npx cache, the Yarn v1 cache, the pub cache, the bun cache,
  Cypress and Playwright browser builds, or TypeScript's typings cache removed the
  idle files of an entry still in use — a CLI's rarely-run subcommand, a package's
  `pubspec.yaml`, part of a browser build — leaving it looking installed while
  missing files, so the tool broke on the first code path not used in the window.
  Each npx tree, cached package, browser or Cypress version is now one unit: it
  goes whole once nothing inside has been used for N days, or stays whole.
  Caches of self-contained files (npm `_cacache`, Yarn berry zips, pnpm store,
  pip, composer, deno, browser HTTP caches) still prune file by file.

**Deprecated:** 1.5.0 and 1.4.0 carry the defect above (1.4.0 also the Gradle
defect fixed in 1.5.0). If a run of either left a tool broken, `dart pub cache
repair --all`, `npm ci` inside the affected `~/.npm/_npx/<hash>`, or deleting the
affected cache entry restores it.

---

## [1.5.0] — 2026-09-18

The dev-cache safety release. Pruning at a short threshold (`-d 30`) could break
an Android build; this release makes Gradle and Android Studio cleanup
whole-unit only, and fixes a node_modules finder that could never delete.

### Fixed

- **Gradle is no longer pruned file by file.** Before, idle files inside an
  in-use wrapper distribution were deleted individually — including rarely-loaded
  JARs under `lib/plugins/` — while its `.ok` marker stayed, so Gradle never
  re-downloaded them and builds that needed them failed. Files inside
  per-version caches (`fileHashes`, `transforms`) and `modules-2` indexes were
  thinned the same way. Now a distribution goes only as a whole unit when none of
  its `lib/` JARs has been loaded in N days, a per-version cache or daemon dir
  goes whole when idle, and the leftover download zip goes once `.ok` marks the
  unpack complete. `modules-2`, `jars-*`, `transforms-*`, `build-cache-*`,
  `journal-*`, `jdks` and `native` are left to Gradle's own cleanup.
- **Android Studio caches are version units.** `~/.cache/Google` (listed as
  "Chrome ancillary") holds one cache per Android Studio version and was pruned
  file by file, including the current IDE's indexes. Now the newest version is
  always kept and older versions (cache and plugins) go whole once idle; the
  `.home` marker the current IDE reads at startup is ignored when judging idleness.
- **`--node-modules` could never delete.** Every search root is under
  `~/Documents`, which the general guard refuses as a whole, so each pick failed
  with `REFUSE: protected path`. A dedicated guard now accepts only a real
  `node_modules` directory with a `package.json` beside it, inside the search roots.
- **`--node-modules` judged activity by the project directory's mtime**, which
  does not change when files in `src/` are edited — active projects were listed
  and idle ones hidden. It now uses the newest source file in the project, and in
  the whole repository for a monorepo workspace.
- **`--self-test` always exited 0** (ISSUE-001), so `npm test` could never fail.
  `--self-test`, `--export` and `--doctor` now propagate their status, without the
  crash handler mistaking a failed check for a crash.
- **`--export` ignored the npx data directory** and looked only in the package's
  own `reports/`, missing every report written by an `npx` run.
- **Crash and debug bundles** are written only to an absolute, newline-free
  directory, falling back to `~/.linux-cleanup/feedback` (ISSUE-004).
- The weekly cron entry logs to `$LOG_DIR/cron.log`, as `--help` says.

### Added

- **Docker cleanup:** build cache and dangling images older than N days, in
  all-safe and the developer-tools step. Skipped when the daemon is not already
  running, so a socket-activated (on-demand) Docker is never started by a cleanup.
  Containers, volumes, networks and tagged images are never touched.

### Changed

- `--system -y` no longer drops the kernel page cache: it frees no disk and
  briefly slows the machine. Answer the prompt yourself to run it.
- `--help` states exactly where the tool writes (ISSUE-002), and
  `LINUX_CLEANUP_HOME` is documented (ISSUE-003).

---

## [1.4.0] — 2026-07-11

The relicensing release: linux-cleanup becomes permissive open source and opens
to outside contributions. No behaviour change — the CLI surface, safety guards,
and staleness gates are identical to 1.3.1.

### Changed

- **Relicensed to the [MIT License](./LICENSE).** linux-cleanup was previously
  distributed under a custom "Source-Available · No-Derivatives · Non-Commercial
  v1.0" license. It is now permissive, OSI-approved open source: free to use,
  modify, fork, redistribute, and use commercially, with attribution. The MIT
  "AS IS / no liability" disclaimer replaces the prior warranty, liability,
  and indemnification terms. `package.json` now declares `"license": "MIT"`,
  `lib/common.sh` reports `MIT License` in every CLI, TUI, help, and report
  surface, and all README/docs references were updated accordingly. (Applies
  going forward; previously published releases keep the license they shipped
  under.)
- **`bugs.url` now points at GitHub Issues** (`https://github.com/aoneahsan/linux-cleanup/issues`)
  instead of a `mailto:` link, so `npm bugs` and the npmjs.com sidebar resolve
  to the public tracker. Email remains available via `bugs.email`.
- **`homepage` now points at the repository** instead of the author's portfolio
  site, so the npmjs.com "Homepage" link leads to the project.
- **`description` shortened** to a single line matching the README tagline. The
  previous description was a keyword list that also claimed a specific
  reclaimable range; how much a run reclaims depends entirely on the machine, so
  the claim was removed rather than restated.
- **`keywords` trimmed** from 18 to 12 genuine search terms.

### Added

- **Root [`CONTRIBUTING.md`](./CONTRIBUTING.md)** — the fork-and-PR flow, how to
  request collaborator access, the governance rule that `main` is protected and
  every change lands through a reviewed PR, and the coding standards
  (safety-first, offline-only, ShellCheck-clean, Bash 4+).
- **GitHub issue templates** under `.github/ISSUE_TEMPLATE/` — bug report,
  feature request, contributor-access request, plus a `config.yml` routing
  security reports and support links.
- **`funding`** in `package.json`, pointing at the project's support page.
- **`assets/logo.svg`** — the SVG logo master used by the README.
- **README rebuilt to the canonical package pattern** — the destructive nature
  of the tool and the absence of any undo now appear above the installation
  instructions, the environment-variable table records that
  `LINUX_CLEANUP_HOME` is read by the Node launcher only, and every link is
  absolute so it resolves when rendered on npmjs.com.

### Notes

- Users installing from npm are still on 1.3.1 and therefore still receive the
  old license text. Publishing 1.4.0 is what delivers the relicense to them.
- 1.3.0 appears below but was never published to npm; its changes reached users
  as part of 1.3.1.

---

## [1.3.1] — 2026-05-10

Documentation-only release. No behaviour changes.

### Added

- Comprehensive [`docs/`](./docs/README.md) tree (~32 pages, ~272 KB)
  structured along the [Diátaxis framework](https://diataxis.fr/):
  tutorials, how-to guides, reference, explanation. Every cleanup mode,
  every flag, every output path, every exit code, and the full report
  JSON schema are now documented in their own pages.
- Per-feature pages under `docs/features/` (16 pages) — walkthrough,
  menu, tui, all-safe, scan, system-cleanup, personal-stale-files,
  partial-downloads, home-audit, node-modules-finder, globals-audit,
  doctor, editor-extensions, reports, shell-alias-and-cron,
  feedback-and-crash-bundles.
- Reference pages under `docs/reference/`: cli-flags, modes,
  environment-variables, output-paths, exit-codes, report-schema.
- How-to recipes: reclaim-the-most-space, send-a-bug-report, uninstall.
- Top-level: installation, quick-start, safety, faq, troubleshooting,
  about-the-author.
- Root `README.md` gains a "Full documentation" section linking the
  most-used pages so the docs are discoverable from the project landing
  page.

### Notes

- Code, safety guards, and CLI surface are unchanged from 1.3.0.
- Internal doc links verified — no broken references.

---

## [1.3.0] — 2026-05-10

Final-polish release: visual TUI menu, automatic crash-bundle capture on
unexpected failure, and a tightened feedback loop. No new cleanup logic;
existing safety guards and staleness gates are unchanged.

### Added

- **TUI mode (`-t` / `--tui` / `-g` / `--gui`)** — whiptail/dialog-driven
  menu for users who prefer pointing-and-shooting over CLI prompts. Each
  selection drops back to the regular CLI output for the run, then loops
  back to the menu. Falls back gracefully when neither tool is installed
  with a copy-paste install hint per distro family (apt / dnf / pacman).
- **Automatic crash-bundle capture** — installs an EXIT trap that, on any
  unexpected non-zero exit (signal, syntax error, unset variable under
  `set -u`, kill, etc.), writes a self-contained `crash-<stamp>.tar.gz`
  to `~/.linux-cleanup/feedback/` containing the active session log, the
  most-recent JSON report, and a system manifest. Prints a one-liner the
  user can email to the author. Suppressed on clean exit, `Ctrl-C` (130),
  `SIGTERM` (143), and argument-parse exits (2). No network calls — the
  bundle stays on the user's machine until they choose to share it.
- TUI **About** dialog with version, contact info, license, and privacy
  guarantee inline.
- Help text and examples updated to surface `-t` / `--tui`.

### Changed

- Banner and session-summary suppression list now includes `tui` mode so
  the dialog isn't fighting log/banner output.

### Notes

- Feedback / contact / debug-bundle workflows from 1.2.x are unchanged
  and remain the recommended way to file bugs (`linux-cleanup --feedback`,
  `linux-cleanup --debug-bundle`). The new crash trap simply automates
  bundle creation when something blows up unexpectedly.

---

## [1.2.2] — 2026-05-10

### Fixed

- Minor bug fixes and internal stability improvements.

---

## [1.2.1] — 2026-05-10

Extends the v1.2.0 staleness gate to anything that's a "tool" rather than
a regenerable cache. Software/tool deletions now require BOTH conditions:
no active software depends on the asset, AND the user hasn't touched it
in ≥`--days` days (default 100).

### Changed

- **Android AVDs (`clean_android_avd`)** — was wiping the whole `~/.android/avd`
  on confirm. Now inspects each `*.avd` directory as a unit, pairs it with
  its sibling `*.ini` config, and prunes the pair only when every file in
  the AVD is ≥${DAYS}d idle. Recently-used emulator profiles survive intact.
- **VS Code / Cursor superseded extensions (`clean_editor_old_extensions`)**
  — the "newer version exists" check covered condition #1; we now also
  require the superseded version's directory to be ≥${DAYS}d idle before
  it qualifies for deletion. Recently-loaded older versions are listed but
  kept. Output now shows per-version idle days.
- **Flatpak user data (`clean_flatpak_user`)** — `~/.local/share/flatpak`
  hosts INSTALLED user-scope flatpak apps, not just caches. The module now
  refuses to touch the tree if any user-scope app is installed (queried via
  `flatpak list --user --app`) and additionally requires ≥${DAYS}d idle on
  the tree before any prune. The safer dependency cleanup is delegated to
  `flatpak uninstall --user --unused`, which the module now points to.

### Added

- **`newest_access_age_days <path>`** in `lib/common.sh`. Returns the days
  since the freshest atime/mtime anywhere under the path. Used by AVD,
  extension, and flatpak modules to enforce the idle gate at unit level.
- **`prune_stale_units <root> <days> [glob]`** helper. Treats each
  top-level child as an indivisible unit so partial-prune can't corrupt
  state (designed for AVDs, editor extensions, tool installs).

### Why

A user pointed out that v1.2.0 still wiped Android AVDs wholesale, and
that the same logic should apply to anything that's a "tool" rather than
just a cache: don't remove software the OS or another tool still depends
on, and don't remove software the user themselves used recently. v1.2.1
applies that two-condition rule consistently.

---

## [1.2.0] — 2026-05-10

Default delete strategy is now **stale-only**: nothing inside a target cache
is removed unless its files have been untouched (both atime and mtime) for
≥ `--days` days (default 100). This protects rarely-used-but-valuable
assets — Gradle wrapper distros (`~/.gradle/wrapper/dists/gradle-X.Y-all/…`)
opened every 1-2 months, Playwright browsers for an old release branch,
yarn-cached tarballs of pinned dependencies, etc. — that earlier versions
wiped wholesale.

### Changed

- **`clean_target` (the shared cleaner used by all cache modules) now
  prunes by default**, not full-wipes. It walks the target with
  `find -type f \( -atime +DAYS -a -mtime +DAYS \) -delete`, then sweeps
  empty directories. Recently-used files survive; the directory shell stays
  in place so subsequent tools find their config.
- **`run_all_safe` (`--all-safe`) batch flow now prunes per target** in
  the same way. The summary reports bytes freed AND bytes still kept per
  target, so you can see what survived and why.
- **`clean_npm_cache` honors the staleness gate** instead of always running
  `npm cache clean --force` (which ignored age). Full-purge mode still calls
  the npm CLI when available.
- The pre-run banner now prints "Delete strategy: prune ≥Nd" or
  "Delete strategy: FULL PURGE" so it's unambiguous what will happen.

### Added

- **`--purge-all` flag** restores the pre-1.2.0 wipe-the-whole-thing
  behavior for users who genuinely want it (e.g. reclaiming maximum disk
  before reimaging). The flag is documented prominently in `--help` with
  the trade-off spelled out.
- **`prune_stale <root> <days>`** helper in `lib/common.sh`. Public API for
  modules: refuses protected paths, deletes only files where BOTH atime
  and mtime exceed the threshold, sweeps empty dirs left behind, echoes
  bytes freed.

### Why

The 1.1.0 default deleted entire cache trees on confirm, which was the
right call for `~/.cache/yarn` (regenerates fast) but the wrong call for
`~/.gradle/wrapper/dists/` (a 230 MB download you might genuinely need
again next month). The 100-day threshold cleanly separates "I touched
this recently and would miss it" from "I haven't opened this in over
three months and it's safe to reclaim". Power users can still force the
old behavior with `--purge-all` or sharpen the gate with `-d 30`.

---

## [1.1.0] — 2026-05-10

Safety hardening release. Closes the door on globally installed packages
and shell-init files ever being touched by any cleanup path.

### Fixed

- **pnpm globals no longer wiped.** Cleanup of the pnpm content store
  previously targeted `~/.local/share/pnpm` (`PNPM_HOME`), which holds
  globally installed packages, bin shims, and the `pnpm` binary itself
  from `pnpm setup`. Cleanup now targets only `~/.local/share/pnpm/store`
  (the regenerable content-addressable cache). Affects `--all-safe`,
  `--menu` option 3, scan, walkthrough, and `--list-targets`.

### Added — safety guards

- **`PROTECTED_EXACT` list** in `lib/common.sh` — exact-match block on
  package-manager install dirs and runtime homes:
  `~/.local/share/pnpm`, `~/.local/share/pnpm/{global,bin,nodejs}`,
  `~/.npm-global*`, `~/.yarn`, `~/.npm`, `~/.config/yarn/global`,
  `~/.bun`, `~/.bun/install/global`, `~/.deno`, `~/.deno/bin`,
  `~/.volta`, `~/.nvm`, `~/.fnm`, `~/.cargo`, `~/.rustup`, `~/go/bin`.
- **`PROTECTED_BASENAMES` list** — `safe_rm` refuses any path whose
  basename matches a shell-init or history file (`.bashrc`, `.profile`,
  `.zshrc`, `.bash_aliases`, `.bash_history`, `.config`, `.local`, etc.),
  regardless of full path.
- **`--all-safe` startup assertion** — aborts with a `BUG:` message if
  any protected runtime dir ever leaks into the target list, preventing
  silent regressions.

### Added — bun + deno coverage

- **bun**: cache cleanup at `~/.bun/install/cache`; install dir
  `~/.bun/install/global` protected.
- **deno**: cache cleanup at `~/.cache/deno`; `~/.deno/bin` protected.
- Both wired into `--all-safe`, `--scan`, and the new `--globals` audit.

### Added — `--globals` audit (read-only)

New mode that lists directly-installed global packages from
**npm / pnpm / yarn / bun / deno**, marks each as `recently used`,
`needed by: <pkg>`, or `STALE — safe to uninstall` (mtime ≥ `--days N`,
default 100, with no other global declaring it as a dependency), and
prints copy-pasteable uninstall commands. **Never deletes anything.**
Works even when the package manager CLI isn't on PATH (filesystem
fallbacks). Available as menu option 18 or `--globals`.

### Added — `--doctor` repair (additive only)

New mode that detects when an installed runtime exists on disk but
isn't wired into `~/.bashrc` (`nvm`, `pnpm`, `bun`, `deno`, `cargo`)
and offers to append the canonical init block. **Only appends with
confirmation. Never deletes or modifies existing lines.** Available as
menu option 19 or `--doctor`.

### Changed

- `--all-safe` now prints explicit "globals are PRESERVED" and
  "shell-init files are NEVER touched" notices in its preamble.

---

## [1.0.0] — 2026-05-09

Initial public release.

### Distribution

- **Published as an npm package** under the `@aoneahsan` scope — runnable
  via `npx linux-cleanup` (zero install) or
  `npm install -g linux-cleanup` (persistent install). The npm
  package ships a thin Node.js launcher (`bin/linux-cleanup.js`) that locates
  the bash entry point and routes logs/reports to `~/.linux-cleanup/` so they
  survive npx temp eviction. After global install, the binary is named
  `linux-cleanup` (no scope prefix on the command itself).
- **Persistence model:** when run via npx, reports + logs persist at
  `~/.linux-cleanup/{logs,reports}/`. Override with `LINUX_CLEANUP_HOME=/path`.
- **Direct git clone** still works — logs/reports stay in the clone.

### Features

- **Default guided walkthrough** — 10-step interactive cleanup covering every
  category, with progress headers, action prompts (`a` run / `s` skip / `q` quit),
  per-step bytes-freed display, and running-total tracking.
- **Allowlist-based safety** — `safe_rm` refuses any path inside a curated list
  of protected directories (`~/Documents`, `~/.ssh`, `~/.gnupg`, `~/.config`,
  `~/.claude`, system roots, etc.) and bare `$HOME` / `/`.
- **Personal-data interactive-only** — never auto-batched, never `--yes`-able.
- **Cleanup categories:**
  - Package-manager caches: yarn v1, yarn berry, npm, npx, pnpm store + cache,
    composer, pip
  - Application caches: Chrome, Firefox/Mozilla, Brave, Chromium, Edge, Vivaldi,
    Gradle build caches + wrapper, Cypress, Playwright, TypeScript watcher, Zoom
  - Developer tools: Android AVDs, Flutter pub-cache, Dart analysis server,
    Flatpak runtimes
  - Editor extensions: VS Code / Cursor superseded versions
  - Project artifacts: stale `node_modules` finder
  - Personal: partial / orphan downloads, stale large files
  - System (sudo): apt, journal, snap revisions, kernels, /tmp, page-cache
- **Session reports** — canonical JSON (schema v1) saved on every run with
  on-demand Markdown / HTML export. HTML uses dark-mode-aware embedded CSS.
- **Reports manager** (`--reports`) — list, convert, view, open in browser,
  delete past reports.
- **Non-interactive export** (`--export FMT ID`) — script-friendly conversion.
- **Self-test** (`--self-test`) — verifies dependencies, syntax of every shell
  file, and safety-guard sanity (`is_protected` returns TRUE for `/`, `$HOME`,
  `~/Documents`, `/etc`, etc.).
- **Optional flags:** `--no-report` (skip JSON session report),
  `--cleanup-logs` (delete this run's log files at finish — reports always
  preserved).
- **`--feedback`** — prints structured bug-report instructions, what to
  include, where to send, and offers to open a pre-filled `mailto:` draft in
  the user's default mail client (with system info auto-filled).
- **`--debug-bundle`** — packages the latest log + latest JSON report + a
  system manifest (distro / kernel / bash / Node / jq versions + self-test
  output) into a single `tar.gz` at `~/.linux-cleanup/feedback/` for easy
  email attachment. Reviewable before sending.
- **Privacy:** the tool makes zero network calls. No telemetry. No analytics.
  No crash reporting. Logs and reports stay on the user's machine; the only
  data that leaves is what the user chooses to email.
- **Credits in every artifact:** log files start with a self-attributing
  header (tool name, version, author, license, date), JSON reports include a
  top-level `credits` block with author info, HTML reports footer credits the
  tool. Reproducible and clearly attributed.
- **Setup helpers:**
  - `--install-alias` — adds `cleanup` alias to `~/.bash_aliases` or `~/.zshrc`
  - `--install-cron` — schedules weekly all-safe run (Sunday 03:00)
  - `--uninstall-alias`, `--uninstall-cron` — clean removal
- **Modes:** `--walkthrough` (default), `--menu`, `--all-safe`, `--scan`,
  `--stale`, `--system`, `--partials`, `--audit`, `--node-modules`,
  `--editor-ext`, `--reports`, `--list-targets`, `--version`.
- **`NO_COLOR` env support** + `--no-color` flag.
- **All output stays inside the project folder** — logs in `logs/`, reports in
  `reports/`, cron logs in `logs/cron.log`.

### Security / safety hardening

- HTML reports escape all JSON-derived values via `jq`'s `@html` filter to
  prevent injection from malformed reports.
- `command -v` guards on every optional dependency (`snap`, `crontab`,
  `xdg-open`, `jq`).
- `realpath -m` resolves symlinks before any protected-path check, so a
  symlink cannot evade the allowlist.

---

Every release is published to [npm](https://www.npmjs.com/package/linux-cleanup);
the source lives at [github.com/aoneahsan/linux-cleanup](https://github.com/aoneahsan/linux-cleanup).
