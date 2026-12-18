# RUS PDF Editor — Release / Deployment Guide

This document describes how to deploy (release) RUS PDF Editor to its two build
targets: the macOS build host (`macbook`) and the Windows build host (`win11`).
It is derived from `CLAUDE.md` ("Release / Deployment").

Each platform is built **natively on its own machine** (no cross-compilation).
`.env` `APP_VERSION` is the single source of truth for the version;
`scripts/bump-version.sh` bumps it (and checks the live update feeds), and
`scripts/sync-pkg.js` copies it into `package.json`. Both build wrappers stage
local artifacts, upload to the Cloudflare R2 mirror and the GitHub release
(`utarn/rus-pdf`), then commit and push the `update-server-build/` mirror.

## Deployment targets

| Target | Platform | SSH | Repo path on host | Build wrapper |
|--------|----------|-----|-------------------|---------------|
| `macbook` | macOS (arm64) | `ssh macbook` (`Utarns-MacBook-Pro.local`, 10.88.0.3) | `~/projects/rus-pdf` | `./build-pdf-mac.sh` |
| `win11` | Windows 11 (x64) | `ssh win11` (`utarn@10.88.0.2`) | `D:\projects\rus-pdf-desktop` | `.\build-pdf-win.ps1` |

When the machine running the deployment is itself the MacBook (hostname
`Utarns-MacBook-Pro.local` / `Utarns-MacBook-Pro.local`), run the macOS build
directly — `ssh macbook` is only for driving it from another machine. The
Windows host cannot be built from macOS; it must be built on `win11`.

> Note: `pu` / `chaleen@10.88.0.13` is the old Windows host and is currently
> down. Use `win11`.

## Before you deploy

1. **Identify the host first** — never assume the target is remote (see the
   table above).
2. **Bump and push before the remote build.** On the MacBook run
   `./scripts/bump-version.sh` (checks the live feeds and updates `.env` +
   `package.json`), commit `package.json` and push `main` to `origin` so `win11`
   can `git pull --ff-only`.
3. `.env` is untracked, so update its `APP_VERSION` on `win11` as well (run
   `bash scripts/bump-version.sh` in Git Bash there, or edit `.env` and run
   `node scripts/sync-pkg.js`) before building.
4. Typical release order from the MacBook: Windows build on `win11`
   (`.\build-pdf-win.ps1`) → macOS build locally (`./build-pdf-mac.sh`). Both
   wrappers upload artifacts and commit/push their `update-server-build/` mirror,
   so run `git pull --ff-only` on the other host before its build.

## Target: `macbook` (macOS, over SSH)

- **Host / repo**: host `Utarns-MacBook-Pro.local` (10.88.0.3); repo
  `/Users/utarn/projects/rus-pdf`.
- **Prerequisites**: `.env` with `APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD`,
  `APPLE_TEAM_ID`; **Developer ID Application** certificate in the login
  keychain; authenticated `gh`; `rclone` configured for the R2 bucket.
- **Flow**:

  ```bash
  export PATH=/opt/homebrew/bin:$PATH        # non-login SSH does not load Homebrew
  cd ~/projects/rus-pdf
  git pull --ff-only
  ./scripts/bump-version.sh                  # e.g. 0.8.80 -> 0.8.81 (checks live feeds)
  ./build-pdf-mac.sh                         # build -> sign -> notarize -> stage -> R2+GitHub -> commit/push
  ```

- `build-pdf-mac.sh` = `scripts/build-macos.sh` + `scripts/stage-artifacts-mac.sh`
  + `update-server-build/sync-mac.sh` + `git add/commit/push "Add Mac build"`.
- **Artifacts**: `dist/*-mac-arm64.dmg|zip` (arm64 only; Intel x64 dropped),
  GitHub assets use versionless stable names plus `latest-mac.yml`.

### macOS SSH caveats

- Prepend `/opt/homebrew/bin` to `PATH`, otherwise `git-lfs`, `gh`, `glab`, and
  `rclone` may be missing.
- The git credential helper is `glab auth git-credential`, whose OAuth token can
  be expired/unavailable over non-interactive SSH. Use GitLab SSH auth
  (repo-local: `git config url."git@gitlab.com:".insteadOf "https://gitlab.com/"`).
- `gh` must have a valid token, otherwise the GitHub publish step fails
  (`gh auth status`).
- `codesign` from an SSH session fails with `errSecInternalComponent` when the
  login keychain is locked — unlock it first.
  - The login keychain password is available as the global env var
    `$KEYCHAIN_PASSWORD` on the Linux workstation (never commit it). Pipe it on
    stdin so it never appears in `ps` output or shell history. Do **not** add
    `-tt`: a pty echoes the piped password before `stty -echo` can take effect.

    ```bash
    printf '%s\n' "$KEYCHAIN_PASSWORD" | ssh macbook '
      IFS= read -r p
      security unlock-keychain -p "$p" ~/Library/Keychains/login.keychain-db
    '
    ```

  - Verify before starting a long build by signing a throwaway file:

    ```bash
    ssh macbook 'cp /usr/bin/true /tmp/signtest && \
      codesign --sign "Developer ID Application: Utarn Buranasaksee (KT895338T5)" \
      --timestamp --force /tmp/signtest && rm /tmp/signtest'
    ```

  - Screen unlock alone is **not** sufficient for an SSH session.
  - Only if it still fails after unlocking is the key's partition list the
    problem; that is a one-time setup, run **in the Mac's GUI Terminal** (it may
    prompt for the keychain password):

    ```bash
    security set-key-partition-list -S apple-tool:,apple:,codesign: -s \
      ~/Library/Keychains/login.keychain-db
    ```

## Target: `win11` (Windows, SSH or interactive RDP)

- **Host / repo**: `ssh win11` (`utarn@10.88.0.2`); repo
  `D:\projects\rus-pdf-desktop`.
- **Prerequisites**: SafeNet Authentication Client; the **NTI USB eToken**
  plugged into the Windows machine (SafeNet Token JC 0, cert CN
  `NEW TECHNOLOGY INFORMATION CO., LTD.` — `scripts/build-windows.ps1`
  auto-selects it via `CSC_ALIAS`); Java 21; authenticated `gh`; `rclone`
  configured; `.env`.
- **Flow**:

  ```powershell
  ssh win11
  cd D:\projects\rus-pdf-desktop
  git pull --ff-only
  # bump .env APP_VERSION (Git Bash): bash scripts/bump-version.sh
  .\build-pdf-win.ps1
  ```

- Over non-interactive SSH, run the wrapper under PowerShell 7 (`pwsh`):

  ```powershell
  pwsh -NoProfile -ExecutionPolicy Bypass -File .\build-pdf-win.ps1
  ```

  Windows PowerShell 5.1 treats pnpm's stderr output in the packaging
  `2>&1 | Tee-Object` pipeline as a terminating error under
  `$ErrorActionPreference = "Stop"`, so the retry loop reports failure even
  though electron-builder succeeded. Prepend the real cargo and rclone dirs to
  `PATH` (see below).
- `build-pdf-win.ps1` = `scripts/build-windows.ps1` (install/build, sign,
  package x64) + `scripts/stage-artifacts-win.ps1` +
  `update-server-build/sync-win.ps1` + `scripts/stage-github-release.mjs` +
  `scripts/publish-github.mjs` + `git commit/push "Add windows build"`.
  It passes `-RequireSigning`, so a missing token/PIN fails the release instead
  of publishing an unsigned installer. Use `-AllowUnsigned` only for internal
  test builds.
- **Artifacts**: `dist/*win-x64-setup.exe` (x64 only); GitHub stable name
  `rus-pdf-editor-win-x64-setup.exe` plus `latest.yml`.
- **Installed token tooling**: SafeNet Authentication Client,
  `C:\Windows\System32\eTPKCS11.dll`, `C:\signtool\signtool.exe` (verification
  only), Java 21.

### Windows signing & PIN-failure stop rule (mandatory)

Signing is non-interactive: Jsign 7.6 + the USB eToken's PKCS#11 interface
(`--storetype ETOKEN --storepass env:ETOKEN_PIN`). The PIN is stored once with
DPAPI for the `utarn` user and decrypted by `scripts/build-windows.ps1`. Works
over SSH provided the token is plugged in. Full details and optional PKCS#12
opt-in: `docs/WINDOWS_SIGNING.md`.

**If a signing attempt reports `CKR_PIN_INCORRECT`, `CKR_PIN_LOCKED`,
`CKR_PIN_EXPIRED`, or `FailedLoginException`, stop immediately and ask the user
to unlock/reset the eToken with SafeNet Authentication Client** (the user PIN
lock is only cleared with the admin PIN/PUK) and re-run
`scripts/set-etoken-pin.ps1`. Never retry automatically: each attempt spends one
user-PIN try, and three wrong attempts lock the token (`CKR_PIN_LOCKED`,
happened 2026-11-29). `scripts/build-windows.ps1` therefore aborts its 3-attempt
packaging retry loop on these errors instead of retrying (the retries remain for
transient electron download failures). The PIN itself is never committed; it
lives in the per-user DPAPI store.

**One-time PIN setup** (run on the Windows host as user `utarn`, token plugged
in):

```powershell
cd D:\projects\rus-pdf-desktop
powershell -ExecutionPolicy Bypass -File scripts/set-etoken-pin.ps1
```

Alternatively set `ETOKEN_PIN` as a CI secret. Never commit the PIN. Over SSH,
store it non-interactively with
`powershell -ExecutionPolicy Bypass -File scripts/set-etoken-pin.ps1 -FromEnvironment`
and `ETOKEN_PIN` set in the process environment (feed it on stdin rather than a
command line).

### Windows SSH caveats

- **rclone over SSH**: the WinGet `rclone.exe` shim is an untrusted reparse point
  and fails to launch. Prepend the real package directory to `PATH` before
  `sync-win.ps1`, e.g.
  `%LOCALAPPDATA%\Microsoft\WinGet\Packages\Rclone.Rclone_*\rclone-v*-windows-amd64\`.
- **pnpm on this machine**: the default symlinked `node_modules` are rejected as
  "untrusted mount points" by Node/pnpm. `scripts/build-windows.ps1` sets
  `PNPM_CONFIG_NODE_LINKER=hoisted`, `PNPM_CONFIG_DEDUPE_INJECTED_DEPS=false`,
  `PNPM_CONFIG_VERIFY_DEPS_BEFORE_RUN=false`, and temporarily enables
  `injectWorkspacePackages: true` in `pnpm-workspace.yaml` so workspace packages
  are real directories instead of symlinks.
- **electron-builder must stay >= 26.17.0**. In the hoisted layout, `pnpm list`
  reports version-conflicted deps at `.pnpm/...` paths that do not exist on
  disk; collectors before 26.17.0 then fell back to the hoisted root copy. That
  packaged `@noble/hashes@2.4.0` (root) where `pkijs` requires `1.4.0`, and the
  app crashed on startup with
  `ERR_PACKAGE_PATH_NOT_EXPORTED: Package subpath './sha1' is not defined by
  "exports"`. 26.17.0 adds `skipOverrideFallback` plus on-disk hoisted-layout
  detection and resolves the nested copy correctly.
- **Rust toolchain over SSH**: `C:\Users\utarn\.cargo\bin\cargo.exe` is a 0-byte
  symlink that Windows refuses to execute (the same untrusted-symlink class as
  pnpm). Before `scripts/build-windows.ps1`, prepend the real toolchain dir to
  `PATH`: `C:\Users\utarn\.rustup\toolchains\stable-x86_64-pc-windows-msvc\bin`
  (otherwise the LPDF addon step fails with "Program 'cargo.exe' failed to
  run").
- **GitLab auth over SSH on win11**: `gitlab.com:22` is blocked (use HTTPS) and
  the `glab` keyring token cannot be read in a non-interactive logon session
  (`A specified logon session does not exist`). `git pull` / `git push` need an
  HTTPS credential helper available to the session for the build's initial pull
  and final mirror push.

## Build order and platform-only releases

Either platform can be built first for a version. The second build adds its
assets to the existing GitHub tag with `--update` and leaves the other
platform's assets untouched.

The `build-pdf-mac.sh` (via `update-server-build/sync-mac.sh`) and
`build-pdf-win.ps1` wrappers pass `--carry-forward` to
`scripts/stage-github-release.mjs`. For a **platform-only release** the unbuilt
platform's assets and `latest.yml` / `latest-mac.yml` are carried forward so
`releases/latest/download/latest-mac.yml` (or `latest.yml`) stays on the tag and
the other platform's clients do not get a 404 update check. The source is the
current tag when it already carries that platform (second platform built for the
same version), otherwise the newest older release that has all of its stable
assets. The carried platform keeps its own feed version (e.g. `latest-mac.yml`
stays at the previous version); the combined feed generator is version-aware and
leaves a stale platform at its old version. When the other platform is later
built for the same version, its wrapper re-publishes the tag with `--update`,
replacing the carried-forward assets (the winget-pinned installer is replaceable
only when its published copy is byte-identical to an older release's asset, i.e.
was carried forward). An unsigned/missing platform must not be published as the
release's feed.

## Triggering a deployment from a GitHub issue (public tracker)

The public bug tracker `utarn/rus-pdf` runs the Claude Code issue-handler
workflow (`.github/workflows/claude-code.yml`) against the fork
`utarn/claude-code-github-action`. When an issue carries the `claude-code` label,
the action runs Claude Code with the issue content and instructs it to deploy
the app according to the target named in the issue, following this document. The
issue should state the target explicitly — `macbook`, `win11`, or both — and the
action's runner must be able to reach the target host over SSH with the
prerequisites listed above.

## Quick reference

- Version source of truth: `.env` `APP_VERSION`; sync with
  `node scripts/sync-pkg.js`.
- Version bump: `./scripts/bump-version.sh` (checks the live update feeds).
- macOS (arm64): `./build-pdf-mac.sh` on `macbook`.
- Windows (x64): `.\build-pdf-win.ps1` on `win11` (under `pwsh` over
  non-interactive SSH).
- Mirror commit/push is done by the wrappers (`update-server-build/sync-*.sh|ps1`).
