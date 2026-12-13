---
name: pilot-clone
description: >-
  Spin up, work inside, test, and safely tear down an isolated Frappe Pilot bench
  clone (APFS CoW on macOS, hardlinks/reflinks on Linux; own MariaDB database,
  Redis, ports, and Git checkouts) from a golden baseline bench alongside an
  active bench. Use when starting parallel feature work, working in git
  worktrees, reviewing a PR, fixing CI failures on a specific app branch, or
  running isolated Python tests, Playwright E2E, or UI work without touching the
  main bench or `*_golden` benches. Also use for "clone the bench", "spin up a
  test site for this PR", or "pilot clone-bench".
---

# Isolated Frappe Bench Clones with Pilot (macOS & Linux)

Create fast, low-memory isolated clones of a Frappe v16+ bench (`~/pilot/benches/<name>`) with their own MariaDB database, Redis ports, web/socketio ports, assets, and Git checkouts — cloned from a clean, minimal `<app>_golden` baseline bench.

Helper scripts live in [`scripts/`](scripts) and are symlinked into `~/.local/bin` (see [Install the scripts & daily scheduler](#install-the-scripts--daily-scheduler)).

> **Filesystem & speed notes:**
> - **macOS (APFS):** `cp -cR` / `pilot clone-bench --branch current` uses native APFS copy-on-write (~29 MiB physical disk).
> - **Linux (ext4 / Btrfs / XFS):** `pilot clone-bench` uses `cp -a --reflink=auto` (instant CoW on Btrfs/XFS, full copy on ext4). For worktree setups on ext4, `pilot-worktree-setup` symlinks `apps/<app>` directly to the worktree (zero copy), hardlinks read-only upstream apps with symlinked `node_modules`, and overlaps `uv venv` + early bench boot with MariaDB site cloning — bringing full bench + site creation down to **~22–36s** and **~73 MB** incremental disk on ext4.
> - Always clone from a lean `<app>_golden` bench (containing only that project's required apps, with shallow `--depth=1` git repos) rather than a kitchen-sink `dev` bench.

## Rules

1. **Scope lock:** Once a clone or worktree-bound bench exists, do **all** file edits, `git`, `pilot`, `npm`/`yarn`, and Playwright commands inside the clone or worktree. Never edit the main bench (`dev`, `buzz_pilot`, etc.) or any `*_golden` bench.
2. **Always use a golden bench for worktree / isolated work:** Check for `<app>_golden` (e.g., `commera_golden`, `buzz_golden`). If none exists for the project yet, create one first (Section 7).
3. **Node 24 in `PATH`:** Frappe v16+ requires Node >= 24. Before running `pilot`, `npm`, or `yarn`, verify `node -v`; if < 24, prepend `mise` shims or the newest `nvm` v24:

   ```bash
   if [ -d "$HOME/.local/share/mise/shims" ]; then
     export PATH="$HOME/.local/share/mise/shims:$PATH"
   elif ls -d "$HOME"/.nvm/versions/node/v24.* >/dev/null 2>&1; then
     export PATH="$(ls -d "$HOME"/.nvm/versions/node/v24.* | sort -V | tail -1)/bin:$PATH"
   fi
   ```
4. **Never drop unpushed work:** Standalone clones have independent `.git` repositories. Check uncommitted changes, unpushed commits on any branch, and stashes before `pilot drop`.
5. **Always disable `watch_apps_js` on clones** unless explicitly editing Frappe Desk bundles — keeping it off cuts idle clone RAM from ~2.7 GB to ~185 MB. Also disable `frappe-flow_server` (`pilot -b "$NAME" processes disable frappe-flow_server 2>/dev/null || true`).
6. **Keep a clone until its PR merges, then drop it in the same turn.** A running clone costs ~185 MB, so do not stop it right after pushing: CI failures and review feedback need local runs in the same bench. When you see the PR merged, tear down (Section 6) yourself; do not end with "tell me when to drop it". `pilot-clone-prune` and `pilot-worktree-prune` sweep anything that slips through.
7. **Keep `apps/frappe` (and `apps/erpnext`) shallow.** Never run plain `git fetch`, `git fetch origin`, or `git pull` in a shallow repo — it downloads full history (~1–2 GB per repo). Use `git fetch --depth=1 --no-tags origin <branch>`. Check with `git rev-parse --is-shallow-repository`.
8. **Ignore generated build dirt.** Vite/build tools may touch `dashboard/components.d.ts`, `dashboard/yarn.lock`, or compiled CSS. Discard unintended generated changes before committing or tearing down.

---

## 0. Check If Already in a Worktree-Bound Bench (T3 Code / External Worktree)

Before creating a manual clone, check whether the current workspace is an external git worktree already bound to its own Pilot bench:

```bash
GIT_DIR="$(git rev-parse --git-dir 2>/dev/null || true)"
[ -n "$GIT_DIR" ] && [ -f "$GIT_DIR/pilot-bench" ] && cat "$GIT_DIR/pilot-bench"
```

- **If already bound (e.g. a T3 Code worktree thread):** Do **not** create a second clone. Pilot `v1.0.0-rc.11+` natively reads `$GIT_DIR/pilot-bench` and `[[apps]] path = ...` in `bench.toml`, automatically routing `pilot build`, `pilot frappe`, `pilot start`, `pilot stop`, and `pilot list-apps` to the linked `wt-*` bench and its `default_site` with no `-b` or `--site` flag needed.
- **If in an unbound external git worktree** (single-app feature/bug/PR work on `commera`, `buzz`, etc.):
  - `pilot-worktree-setup [--golden <name>] [--golden-site <site>] [--name <bench>] [--rebuild] [--migrate] [--no-start]` — fast-assembles an isolated `wt-*` bench directly from `<app>_golden`:
    - Symlinks `apps/<app>` directly to the worktree (zero copy) and fast-copies read-only upstream apps (`cp -cR` APFS CoW on macOS, `cp -al` hardlinks + symlinked `node_modules` on Linux, independent `.git` metadata).
    - Runs `uv venv` + editable app installs + early bench startup (`systemd-run --user` on Linux, detached session on macOS) in parallel with MariaDB site cloning.
    - Symlinks missing `node_modules` / `dashboard/node_modules` / `frontend/node_modules` / `<app>/builder_plugin/node_modules` from golden when lockfiles match, and automatically handles `@framework/ui` `../../frappe/ui` re-pinning during installs/builds in external worktrees without dirtying `package.json`.
    - Restores `allow_tests`/`developer_mode`/`default_site`, binds `$GIT_DIR/pilot-bench`, waits for `HTTP 200` on `/api/method/ping`, skips no-op `migrate` when no schema/patch/doctype/JSON metadata changed vs golden (pass `--migrate` to force), and rolls back automatically on failure (log saved to `/tmp/pilot-worktree-setup-<bench>.log`).
  - `pilot-worktree-teardown [--bench <name>] [--if-bound] [--no-prune]` — stops the bench (and its `pilot-wt-<bench>.service` unit on Linux) plus any leftover processes scoped to that bench path, drops sites (`--no-backup`), drops the bench, clears `$GIT_DIR/pilot-bench`, and sweeps orphaned `wt-*` benches. Pass `--if-bound` in T3 Code `runOnSettle` hooks so settling a non-worktree thread exits `0` cleanly.
  - `pilot-worktree-prune [--dry-run]` — drops any `wt-*` benches whose linked worktree directory no longer exists on disk.
- **T3 Code automatic hooks (Project Scripts):** Wire `pilot-worktree-setup` and `pilot-worktree-teardown --if-bound` into a Frappe project's T3 Code scripts (via Project Settings → Scripts or `t3_project_update`) so worktree creation and thread settle are completely automatic:
  - **On worktree create (`runOnWorktreeCreate: true`):** `"$HOME/.local/bin/pilot-worktree-setup"` (requires `<app>_golden` to exist first).
  - **On thread settle (`runOnSettle: true`):** `"$HOME/.local/bin/pilot-worktree-teardown" --if-bound` (tears down the bound `wt-*` bench if present and sweeps orphaned `wt-*` benches; safe no-op on local non-worktree threads).
  - *(Note: T3 Code has `runOnWorktreeCreate`, `runOnSettle`, and `stopOnSettle`, with no `runOnUnsettle` hook — if you unsettle a worktree thread whose bench was already torn down, re-run `pilot-worktree-setup`.)*
- **When to use Sections 1–6 instead:** Multi-app edits (e.g., `buzz` + `bwh_payments` together) or standalone clones without an external git worktree.

---

## 1. Pick the Source Golden Bench

Run `pilot ls` to see available benches:
- **Prefer `<app>_golden`** (clean `develop`/`main` baseline with only the apps that project needs, e.g., `commera_golden`, `buzz_golden`).
- **If `<app>_golden` does not exist yet**, create it first (Section 7) so every subsequent worktree/PR clone starts from a clean, lean baseline.
- **Check golden is fresh first.** If it was refreshed more than a day ago, run `pilot-golden-refresh <app>_golden` (Section 7) before cloning:

  ```bash
  GOLDEN="<app>_golden"
  echo "golden age: $(( ($(date +%s) - $(cat "$HOME/pilot/benches/$GOLDEN/.last-refreshed" 2>/dev/null || echo 0)) / 3600 ))h"
  ```
- **Only `--branch current` is safe for shallow repos (`frappe`, `erpnext`).** `--branch default`, `--branch <name>`, and `--app-branches frappe=<name>` all run `git fetch origin +refs/heads/<branch>:...` with no `--depth` (`pilot/core/bench/cloning/branches.py`), which unshallows Frappe/ERPNext (~1–2 GB). Always pass `--branch current`, then checkout only the target app's branch inside the clone (Section 3).

Pick a short, descriptive clone name `<name>` (e.g., `pr-801`, `feat-checkin`, `ci-discounts`). Its site will be `<name>.localhost`.

---

## 2. Create a Standalone Clone

### Path A: From `<app>_golden` (Recommended)

```bash
GOLDEN="<app>_golden"               # e.g. commera_golden or buzz_golden
GOLDEN_SITE="<app>-golden.localhost" # or golden.localhost
NAME="<name>"
SITE="${NAME}.localhost"

# 1. Clone bench (APFS CoW on macOS, reflink/copy on Linux)
pilot -b "$GOLDEN" clone-bench "$NAME" --branch current

# 2. Keep clone lean (~185 MB RSS instead of ~2.7 GB)
pilot -b "$NAME" set-bench-config watch_apps_js false
pilot -b "$NAME" processes disable frappe-flow_server 2>/dev/null || true

# 3. Clone baseline site (streams DB directly, no dump file on disk)
pilot -b "$GOLDEN" clone-site "$GOLDEN_SITE" "$SITE" \
  --target-bench "$NAME" --admin-password admin
```

### Path B: Fallback (When No Golden Bench Exists)

```bash
SRC="<active_bench>"     # e.g. dev or buzz_pilot
SRC_SITE="<site>.localhost"
NAME="<name>"
SITE="${NAME}.localhost"
APP="<target_app>"       # e.g. commera, buzz, bwh_payments
BRANCH="<branch_name>"   # e.g. develop, or PR head branch

pilot -b "$SRC" clone-bench "$NAME" --branch current --app-branches "${APP}=${BRANCH}"
pilot -b "$NAME" set-bench-config watch_apps_js false
pilot -b "$NAME" processes disable frappe-flow_server 2>/dev/null || true
pilot -b "$SRC" clone-site "$SRC_SITE" "$SITE" \
  --target-bench "$NAME" --admin-password admin
```

---

## 3. Checkout Target Branch & Prep for Tests / Dev

### Checkout Branch (Path A)

`APP` is never `frappe` or `erpnext` without `--depth=1` (Rule 7).

```bash
APP="<target_app>"
APP_DIR="$HOME/pilot/benches/$NAME/apps/$APP"
BASE_SHA="$(git -C "$APP_DIR" rev-parse HEAD)"
```

For **PR review / CI fix**:
```bash
BRANCH="$(gh pr view <PR_NUMBER> --repo <org/repo> --json headRefName -q .headRefName)"
git -C "$APP_DIR" fetch origin "$BRANCH"
git -C "$APP_DIR" checkout -B "$BRANCH" "origin/$BRANCH"
```

For a **new feature**:
```bash
git -C "$APP_DIR" fetch origin develop   # or main
git -C "$APP_DIR" checkout -b "feat/<slug>" origin/develop
```

**Conditional JS/asset rebuild (skip for backend-only branches!):**
```bash
CHANGED="$(git -C "$APP_DIR" diff --name-only "$BASE_SHA"..HEAD)"
if echo "$CHANGED" | grep -qE '(package\.json|yarn\.lock|package-lock\.json)'; then
  if [ -f "$APP_DIR/yarn.lock" ]; then
    yarn --cwd "$APP_DIR" install --frozen-lockfile
  elif [ -f "$APP_DIR/dashboard/package-lock.json" ]; then
    npm --prefix "$APP_DIR/dashboard" ci
  fi
fi
if echo "$CHANGED" | grep -qE '(^dashboard/|^frontend/|^packages/|/public/|\.bundle\.)'; then
  pilot -b "$NAME" build --app "$APP"
fi
```

### Enable Test & Dev Config + Default Site

`pilot clone-site` strips `allow_tests` and `developer_mode` from `site_config.json`. Always restore them and set `default_site`:

```bash
python3 - "$HOME/pilot/benches/$NAME" "$SITE" <<'PY'
import json, sys
from pathlib import Path

bench_dir, site = Path(sys.argv[1]), sys.argv[2]
sc_path = bench_dir / "sites" / site / "site_config.json"
sc = json.loads(sc_path.read_text())
sc["allow_tests"] = 1
sc["developer_mode"] = 1
sc_path.write_text(json.dumps(sc, indent=1) + "\n")

csc_path = bench_dir / "sites" / "common_site_config.json"
csc = json.loads(csc_path.read_text()) if csc_path.exists() else {}
csc["default_site"] = site
csc_path.write_text(json.dumps(csc, indent=1) + "\n")
PY
```

For `buzz` Python tests (if `frappe_factory_bot` is not in `pyproject.toml` dev extras):
```bash
if [ "$APP" = "buzz" ] && ! "$HOME/pilot/benches/$NAME/env/bin/python" -c "import frappe_factory_bot" 2>/dev/null; then
  uv pip install --quiet --python "$HOME/pilot/benches/$NAME/env/bin/python" \
    "frappe-factory-bot @ git+https://github.com/harshtandiya/frappe_factory_bot.git"
fi
```

---

## 4. Start, Migrate, and Read Assigned Port

Each bench has its own Redis ports — **start the bench before running `migrate` or `run-tests`**. `pilot start` stays in the foreground, so run it detached (or via `systemd-run --user` on Linux):

```bash
mkdir -p "$HOME/pilot/benches/$NAME/logs"
nohup pilot -b "$NAME" start >"$HOME/pilot/benches/$NAME/logs/pilot-start.log" 2>&1 </dev/null &
```

Read its auto-assigned `http_port` and wait until `/api/method/ping` returns `HTTP 200`:
```bash
HTTP_PORT="$(python3 -c "import tomllib; print(tomllib.load(open('$HOME/pilot/benches/$NAME/bench.toml','rb'))['bench']['http_port'])")"
for _ in $(seq 1 60); do
  code="$(curl -s -o /dev/null -w '%{http_code}' -H "Host: $SITE" "http://127.0.0.1:$HTTP_PORT/api/method/ping" 2>/dev/null || true)"
  [ "$code" = "200" ] && break
  sleep 0.5
done
pilot -b "$NAME" frappe --site "$SITE" migrate
echo "Ready: http://$SITE:$HTTP_PORT  (Administrator / admin)"
```

---

## 5. Running Tests, E2E, and UI Dev Inside the Clone

- **Python unit/integration tests:**

  ```bash
  pilot -b "$NAME" frappe --site "$SITE" run-tests --module <dotted.test.module>
  # or entire app:
  pilot -b "$NAME" frappe --site "$SITE" run-tests --app "$APP"
  ```
- **Dashboard / Storefront JS tests:**
  - Commera:
    ```bash
    npm --prefix "$APP_DIR/dashboard" run test:unit
    node --test "$APP_DIR/packages/storefront/test/"*.test.js
    ```
  - Buzz:
    ```bash
    yarn --cwd "$APP_DIR/dashboard" test
    ```
- **Playwright E2E:**

  ```bash
  (cd "$APP_DIR" && BASE_URL="http://$SITE:$HTTP_PORT" npx playwright test <spec>)
  ```
- **Live UI / Vite HMR:**

  Pick an unused Vite port (e.g. `8083`, `8085`) so it does not collide with the main bench's `:8080`, or build static assets and browse `http://$SITE:$HTTP_PORT` directly.

---

## 6. Safe Teardown

Tear down as soon as the PR is merged or the user asks (Rule 6). Not before CI is green.

**Easiest:**
- For standalone clones: `pilot-clone-prune --dry-run`, then `pilot-clone-prune`. It drops only non-protected clones whose checked-out branches all have a merged PR, no open PR, and no uncommitted, unpushed, or stashed work.
- For worktree benches: `pilot-worktree-teardown` (inside the worktree) or `pilot-worktree-prune` (after the worktree directory is removed).

**By hand**, verify nothing would be lost first:

```bash
: "${NAME:?set NAME}"
for dir in "$HOME/pilot/benches/$NAME/apps/"*; do
  [ -d "$dir/.git" ] || continue
  dirty="$(git -C "$dir" status --porcelain -- . ':!dashboard/components.d.ts' ':!dashboard/yarn.lock')"
  unpushed="$(git -C "$dir" log --all --not --remotes --oneline)$(git -C "$dir" stash list)"
  if [ -n "$dirty" ] || [ -n "$unpushed" ]; then
    echo "STOP: $(basename "$dir") has uncommitted, unpushed or stashed work!"
    echo "$dirty$unpushed"
    exit 1
  fi
done
```

Once clean (or user explicitly approves discarding changes):
```bash
pilot-worktree-teardown --bench "$NAME" --no-prune
```

---

## 7. Creating & Keeping `<app>_golden` Benches Fresh

### Creating a New Golden Bench (One-Time per Project Stack)

Keep each golden bench minimal — only install the apps that project requires, disable `watch_apps_js` and `frappe-flow_server`, and give each golden bench a unique baseline site hostname (`<app>-golden.localhost`, since Pilot enforces unique site hostnames across all benches on the host). When running from a non-interactive/headless agent shell, redirect `</dev/null 2>&1 | cat` so `pilot new` auto-generates an admin password and Frappe's DB restore skips `pv 2>/dev/tty`.

Example for **Commera** (`commera_golden`):
```bash
GOLDEN="commera_golden"
pilot new "$GOLDEN" --frappe-branch develop --database mariadb </dev/null 2>&1 | cat
pilot -b "$GOLDEN" set-bench-config watch_apps_js false
pilot -b "$GOLDEN" init </dev/null 2>&1 | cat
pilot -b "$GOLDEN" get-app https://github.com/frappe/erpnext --branch develop </dev/null 2>&1 | cat
pilot -b "$GOLDEN" get-app https://github.com/frappe/builder --branch develop </dev/null 2>&1 | cat
pilot -b "$GOLDEN" get-app https://github.com/bwhtech/commera --branch develop </dev/null 2>&1 | cat
pilot -b "$GOLDEN" processes disable frappe-flow_server 2>/dev/null || true
pilot -b "$GOLDEN" new-site commera-golden.localhost --admin-password admin \
  --apps erpnext builder commera </dev/null 2>&1 | cat
date +%s > "$HOME/pilot/benches/$GOLDEN/.last-refreshed"
```
*(Never install legacy `bwh_payments` alongside Commera — Commera uses `bwh-payments-core` from PyPI.)*

Example for **Buzz** (`buzz_golden`):
```bash
GOLDEN="buzz_golden"
pilot new "$GOLDEN" --frappe-branch develop --database mariadb </dev/null 2>&1 | cat
pilot -b "$GOLDEN" set-bench-config watch_apps_js false
pilot -b "$GOLDEN" init </dev/null 2>&1 | cat
pilot -b "$GOLDEN" get-app https://github.com/frappe/payments --branch develop </dev/null 2>&1 | cat
pilot -b "$GOLDEN" get-app https://github.com/bwhtech/bwh_payments --branch develop </dev/null 2>&1 | cat
pilot -b "$GOLDEN" get-app https://github.com/bwhtech/zoom_integration --branch main </dev/null 2>&1 | cat
pilot -b "$GOLDEN" get-app https://github.com/bwhtech/buzz --branch develop </dev/null 2>&1 | cat
pilot -b "$GOLDEN" processes disable frappe-flow_server 2>/dev/null || true
pilot -b "$GOLDEN" new-site buzz-golden.localhost --admin-password admin \
  --apps payments bwh_payments zoom_integration buzz </dev/null 2>&1 | cat
date +%s > "$HOME/pilot/benches/$GOLDEN/.last-refreshed"
```

*(Keep `*_golden` benches **stopped** when idle — they consume zero RAM and only serve as clean clone sources.)*

### Refreshing Golden Benches

`pilot-golden-refresh [bench_name ...]` (defaults to all `~/pilot/benches/*_golden`) fast-forwards every golden app to its upstream tip at `--depth=1`, removes stray refs and tags, and runs `git gc --prune=now`, undoing any accidental unshallow. When anything changed (or `--force`), it updates Python/JS deps, runs `pilot build`, starts the bench temporarily, migrates every site in the golden bench, stops it, and writes `.last-refreshed`. A portable file lock prevents concurrent refreshes.

Run it by hand when a golden bench is older than a day or `develop` gained migrations you need:
```bash
pilot-golden-refresh                     # all *_golden benches
pilot-golden-refresh commera_golden --force
```

---

## Install the Scripts & Daily Scheduler

Symlink all helper scripts into `~/.local/bin`:
```bash
SKILL_DIR="<path to this skill>"
mkdir -p "$HOME/.local/bin"
for s in "$SKILL_DIR"/scripts/*; do
  chmod +x "$s"
  ln -sf "$s" "$HOME/.local/bin/$(basename "$s")"
done
```

### Linux: `systemd --user` Timer (06:00 daily, catches up after downtime)

```bash
mkdir -p "$HOME/.config/systemd/user"

cat > "$HOME/.config/systemd/user/pilot-golden-refresh.service" <<'UNIT'
[Unit]
Description=Refresh Pilot golden benches and prune merged clones
After=pilot-mariadb.service

[Service]
Type=oneshot
Environment=PATH=%h/.local/bin:%h/pilot/bin:%h/.local/share/mise/shims:/usr/local/bin:/usr/bin:/bin
ExecStart=/bin/bash -c '%h/.local/bin/pilot-golden-refresh; %h/.local/bin/pilot-worktree-prune; %h/.local/bin/pilot-clone-prune'
UNIT

cat > "$HOME/.config/systemd/user/pilot-golden-refresh.timer" <<'UNIT'
[Unit]
Description=Daily 06:00 Pilot golden bench refresh and clone prune

[Timer]
OnCalendar=*-*-* 06:00:00
Persistent=true

[Install]
WantedBy=timers.target
UNIT

systemctl --user daemon-reload
systemctl --user enable --now pilot-golden-refresh.timer
```

### macOS: `launchd` Agent (06:00 daily, catches up after sleep)

```bash
cat > ~/Library/LaunchAgents/local.pilot-golden-refresh.plist <<PLIST
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>local.pilot-golden-refresh</string>
  <key>ProgramArguments</key><array>
    <string>/bin/bash</string><string>-lc</string>
    <string>\$HOME/.local/bin/pilot-golden-refresh; \$HOME/.local/bin/pilot-worktree-prune; \$HOME/.local/bin/pilot-clone-prune</string>
  </array>
  <key>StartCalendarInterval</key><dict><key>Hour</key><integer>6</integer><key>Minute</key><integer>0</integer></dict>
  <key>StandardOutPath</key><string>$HOME/Library/Logs/pilot-golden-refresh.log</string>
  <key>StandardErrorPath</key><string>$HOME/Library/Logs/pilot-golden-refresh.log</string>
</dict></plist>
PLIST
launchctl bootstrap "gui/$(id -u)" ~/Library/LaunchAgents/local.pilot-golden-refresh.plist
```
