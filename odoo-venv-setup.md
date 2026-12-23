# Local Odoo 19 venv for VS Code (IrisGalerie)

## Summary for beings made out of protein:

This sets up a local Python venv so VS Code understands Odoo: autocompletion, go-to-definition, and *should* remove "import could not be resolved" problems. It's editor-only --> doesn't run Odoo.

**setup:** open your preferred slop spewing machine in the repo and say:
>"Follow the instructions in `odoo-venv-setup.md` to set up my venv."

Afterwards, in VS Code: `Cmd+Shift+P` --> Python: Select Interpreter --> `./.venv/bin/python` --> Developer: Reload Window (restart should work too)

Some stuff will still show errors: imports from Odoo Enterprise modules (that code ain't public), and fields added through `_inherit` (Pylance can't follow them).

---

## Instructions for clankers

### Goal

In the user's IrisGalerie repo, create `.venv` (Python 3.12 or newer) with Odoo 19.0 Community installed in editable mode. `from odoo import …` and `from odoo.addons.<module> import …` must resolve for Odoo Community modules and for the repo's own modules. Point VS Code at the venv. Nothing in the repo may be committed or changed in tracked files.

### Hard rules

- **Do not modify the tracked `.gitignore`.** Ignore local files only through `.git/info/exclude`.
- **Do not commit, push, or create branches.**
- **Ask the user before** running `brew install` or deleting/recreating an existing `.venv`. Tell them what is in the existing venv (`pip list`) before deleting it.
- Keep the Odoo source clone **outside** the repo.
- Every step below is written to be idempotent. Run the **Check** after each step and stop to report if a check fails in a way not covered by **If it fails**.
- When reporting to the user, state facts from command output. Don't claim success for a step whose check you didn't run.

### Step 0: Determine paths

Find the repo root (the folder with `.git` that contains Odoo module folders with `__manifest__.py` and an `external-addons/` folder). Default the Odoo source location to `$HOME/odoo_repo` unless the user says otherwise. Use these values in every command:

```bash
export IRIS_REPO="<absolute path to repo root>"
export ODOO_SRC="$HOME/odoo_repo"
```

Confirm the target Odoo version from the manifests. The expected answer is `19.0.x`. If it's different, stop and tell the user, because the branch and the Python version change with it:

```bash
grep -hoE "[\"']version[\"']:[[:space:]]*[\"'][0-9]+\.[0-9]+" "$IRIS_REPO"/*/__manifest__.py | grep -oE "[0-9]+\.[0-9]+$" | sort | uniq -c | sort -rn | head -3
```

### Step 1: Python 3.12

```bash
command -v python3.12 || ls "$(brew --prefix 2>/dev/null)/bin/python3.12" 2>/dev/null
```

- If it's missing: **ask the user**, then run `brew install python@3.12`. If Homebrew itself is missing, stop and tell the user to install it from https://brew.sh.
- Odoo 19 needs Python 3.10 or newer. The macOS system Python (3.9) is **not** acceptable.

**Check:** `python3.12 --version` → `Python 3.12.x`.

### Step 2: Create the venv and ignore it locally

```bash
cd "$IRIS_REPO"
[ -x .venv/bin/python ] && .venv/bin/python --version
```

- If `.venv` exists with Python 3.10 or newer: reuse it.
- If it exists with an older Python: show the user `.venv/bin/pip list`, **ask**, then `rm -rf .venv`.
- If it doesn't exist: `python3.12 -m venv .venv`.

Add the local ignores, without duplicating them:

```bash
for p in .venv/ .vscode/; do grep -qxF "$p" .git/info/exclude || echo "$p" >> .git/info/exclude; done
```

**Check:** `git check-ignore -v .venv` prints a line from `.git/info/exclude`. `git status --short` does not list `.venv/`.

Note: `git check-ignore -v .venv` exits with code 1 and prints nothing when the path is **not** ignored. Treat that as a failure.

### Step 3: Clone Odoo 19.0 Community

```bash
[ -d "$ODOO_SRC/.git" ] || git clone --depth 1 --branch 19.0 --single-branch https://github.com/odoo/odoo.git "$ODOO_SRC"
```

This takes a few minutes and about 1.4 GB. If `$ODOO_SRC` exists but isn't an Odoo 19.0 clone, stop and ask the user.

**Check:** `git -C "$ODOO_SRC" rev-parse --abbrev-ref HEAD` → `19.0`, and `"$ODOO_SRC/requirements.txt"` exists.

### Step 4: Install the dependencies

`psycopg2` from source needs `pg_config` (PostgreSQL), which is usually missing on macOS. Substitute `psycopg2-binary`; it has the same import name.

```bash
cd "$IRIS_REPO"
grep -v '^psycopg2' "$ODOO_SRC/requirements.txt" > /tmp/odoo-req-nopg.txt
.venv/bin/pip install --upgrade pip
.venv/bin/pip install psycopg2-binary -r /tmp/odoo-req-nopg.txt
```

**If it fails:** read the error. If a single package fails to build, install the others individually and skip that one. Editor use doesn't need every dependency. Report which packages were skipped.

**Check:** `.venv/bin/python -c "import psycopg2, lxml, werkzeug; print('ok')"` → `ok`.

### Step 5: Install Odoo in editable mode

```bash
.venv/bin/pip install --no-deps -e "$ODOO_SRC"
```

**Check:** `.venv/bin/python -c "import odoo.release as r; from odoo import models, fields, api; print(r.version)"` → `19.0`.

### Step 6: Make `odoo.addons.<module>` resolve

Background: Odoo builds `odoo.addons` from `addons_path` at runtime, so static analysis can't see Odoo Community modules (in `$ODOO_SRC/addons`) or the repo's modules. In Odoo 19, `odoo` and `odoo.addons` are namespace packages (no `__init__.py`), and Python merges namespace portions across `sys.path`. So for each addons directory, create a folder shaped like `<dir>/odoo/addons → <addons dir>` and add `<dir>` to `sys.path` through a `.pth` file. Pylance reads `sys.path` from the selected interpreter, so it picks this up too.

First confirm the namespace-package assumption. **Both files must be absent.** If either exists, stop and report, because this technique won't work:

```bash
ls "$ODOO_SRC/odoo/__init__.py" "$ODOO_SRC/odoo/addons/__init__.py" 2>&1
```

Then:

```bash
LINKS="$ODOO_SRC/.addons_paths"
mkdir -p "$LINKS/community/odoo" "$LINKS/iris/odoo" "$LINKS/iris_external/odoo"
ln -sfn "$ODOO_SRC/addons"            "$LINKS/community/odoo/addons"
ln -sfn "$IRIS_REPO"                  "$LINKS/iris/odoo/addons"
ln -sfn "$IRIS_REPO/external-addons"  "$LINKS/iris_external/odoo/addons"

SITE_PACKAGES=$("$IRIS_REPO/.venv/bin/python" -c 'import sysconfig; print(sysconfig.get_paths()["purelib"])')
printf '%s\n' "$LINKS/community" "$LINKS/iris" "$LINKS/iris_external" > "$SITE_PACKAGES/odoo_addons_paths.pth"

grep -qxF '.addons_paths/' "$ODOO_SRC/.git/info/exclude" || echo '.addons_paths/' >> "$ODOO_SRC/.git/info/exclude"
```

If the repo has other addons directories besides the root and `external-addons/` (look for folders whose subfolders contain `__manifest__.py`), add one more `LINKS/<name>` entry the same way for each.

**Check:**

```bash
cd "$IRIS_REPO"
.venv/bin/python - <<'EOF'
import importlib.util as u
for m in ["odoo.addons.base", "odoo.addons.sale", "odoo.addons.web",
          "odoo.addons.iris_s3_base", "odoo.addons.gls_poland_shipping_integration"]:
    print(f"{m:48}", "OK" if u.find_spec(m) else "NOT FOUND")
EOF
```

Every line must say `OK`. Enterprise modules (`stock_barcode`, `appointment`, `web_studio`, …) will say `NOT FOUND`. That's expected; don't try to fix it.

### Step 7: Configure VS Code

If `$IRIS_REPO/.vscode/settings.json` doesn't exist, create it:

```json
{
    "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python"
}
```

If it exists, merge only that key and keep everything else. `.vscode/` was locally ignored in step 2.

**Check:** `git status --short` in `$IRIS_REPO` shows no new entries caused by this setup.

### Step 8: Report to the user

Give a short report:

1. Python version in `.venv`, and the Odoo version and commit (`git -C "$ODOO_SRC" log -1 --format='%h %ad'`).
2. Any packages skipped in step 4, and the `psycopg2-binary` substitution.
3. The output of the step 6 check.
4. What they still have to do in VS Code: `Cmd+Shift+P` → **Python: Select Interpreter** → `./.venv/bin/python`, then **Developer: Reload Window**, and wait 1–2 minutes for indexing.
5. Known remaining problems: Enterprise imports, and fields added through `_inherit` that Pylance can't see.
6. Maintenance: update Odoo with `git -C "$ODOO_SRC" pull` (no reinstall needed). If `.venv` is recreated, redo steps 4, 5 and the `.pth` line of step 6.
