```markdown
# Antigravity (`agy`) Cross-Machine Sync Runbook

Synchronize your Antigravity (`agy`) conversation history, `brain` artifacts, knowledge base, annotations, custom skills, workflows, and global rules across **Windows** and **macOS** machines using a private GitHub repository (`antigravity-sync`).

---

## Quick-Start TL;DR

1. **Create the private data repo (Primary Machine):** Initialize Git inside `~/.gemini/antigravity`, apply the allowlist `.gitignore` (tracking `conversations/`, `brain/`, `knowledge/`, `annotations/`, `skills/`, `rules/`, `global_workflows/`, and a hardlinked `GEMINI.md`), and push to a private `antigravity-sync` repo via `gh repo create`.
2. **Clone onto secondary machines:** Fetch `origin/main` into `~/.gemini/antigravity` on your second Mac or Windows PC (`git checkout -f -B main origin/main`) and re-link `GEMINI.md`.
3. **Install the `agy-pull` / `agy-push` / `agy-sync` wrappers:** Add the shell functions to your PowerShell profile and `~/.zshrc` so every sync checks that Antigravity (UI, IDE, or CLI) is closed first and prompts before pushing any `.db` file over **95 MB**.
4. **Daily rhythm:** Run `agy-pull` before opening Antigravity, and `agy-push` (or `agy-sync`) after closing it completely.
5. **Cross-OS caveat (`Mac ↔ PC`):** Chat history syncs across OSes, but a session's shell working directory stays locked to the OS where it started—when switching between macOS and Windows on a coding project, open a new workspace in the local project folder and reference `conversation://<id>` in a fresh chat.

---

## Architecture & Sync Topology

```mermaid
flowchart LR
    subgraph M1["Primary Machine (Windows or macOS)"]
        AG1["~/.gemini/antigravity"]
        G1["~/.gemini/GEMINI.md<br/>(Hardlinked)"]
        L1["Local UI/IDE Settings<br/>& DBs > 95 MB (Ignored)"]
        G1 <--> AG1
    end

    subgraph GH["GitHub (Private Repo)"]
        REPO[("antigravity-sync<br/>branch: main")]
    end

    subgraph M2["Secondary Machine (Windows or macOS)"]
        AG2["~/.gemini/antigravity"]
        G2["~/.gemini/GEMINI.md<br/>(Hardlinked)"]
        L2["Local UI/IDE Settings<br/>& DBs > 95 MB (Ignored)"]
        G2 <--> AG2
    end

    AG1 <-->|"agy-push / agy-pull"| REPO
    REPO <-->|"agy-pull / agy-push"| AG2
```

> **⚠️ Important Warning — Moving Between macOS and Windows (`Mac ↔ PC`):**
> Syncing `antigravity-sync` brings your full chat history, `brain` artifacts, and skills to the other OS, **but each chat session's workspace and shell working directory remain permanently bound to the OS path where it started** (e.g., `/Users/<user>/Documents/my-project` vs. `C:\Users\<user>\Documents\my-project`).
>
> When switching from macOS to Windows (or vice versa) on an active coding project, terminal commands inside the old synced chat will fail (`no such directory`) before the shell can launch. To continue working:
> 1. **Clone or bring your project code** onto the new OS.
> 2. **Open a new Antigravity project/workspace** pointed at that local OS folder.
> 3. **Start a new chat** in that workspace and reference your previous synced session (`conversation://<session-id>`) to pull its context forward.
>
> See **[Cross-OS Project & Chat Handoff (macOS ↔ Windows)](#cross-os-project--chat-handoff-macos--windows)** below for the full step-by-step workflow.

### What Syncs vs. What Stays Local

| Category | Paths | Synced via GitHub? | Notes |
| :--- | :--- | :---: | :--- |
| **Sessions & Memory** | `conversations/`, `brain/`, `knowledge/`, `annotations/` | **Yes** | Core SQLite databases and session artifacts |
| **Skills & Workflows** | `skills/`, `rules/`, `global_workflows/` | **Yes** | Custom agent skills and reusable workflows |
| **Global Instructions** | `~/.gemini/GEMINI.md` | **Yes** | Hardlinked into `.gemini/antigravity/GEMINI.md` |
| **OS UI/IDE Settings** | `settings.json`, window layouts, SQLite UI caches | **No** | Avoids cross-OS path and display conflicts |
| **Oversized Databases** | Individual `*.db` files `> 95 MB` | **Optional** | Prompted at push time to stay under GitHub's 100 MB limit |

---

## Scenario Quick Router

Identify which computer holds your existing Antigravity history (**Primary Machine**) and which computer you want to sync to (**Secondary Machine**), then follow the matching blocks in order:

```mermaid
flowchart TD
    START{"Which devices are<br/>you syncing?"}
    S1["Scenario 1: PC → MacBook"]
    S2["Scenario 2: MacBook → PC"]
    S3["Scenario 3: PC → Windows Laptop"]
    S4["Scenario 4: Mac → Other Mac"]

    START --> S1 & S2 & S3 & S4

    S1 --> P1["Part 1: Block 1A (Windows Primary)<br/>Part 2: Block 2B (macOS Secondary)<br/>Part 3: Block 3A (PC) + Block 3B (Mac)"]
    S2 --> P2["Part 1: Block 1B (macOS Primary)<br/>Part 2: Block 2A (Windows Secondary)<br/>Part 3: Block 3B (Mac) + Block 3A (PC)"]
    S3 --> P3["Part 1: Block 1A (Primary PC)<br/>Part 2: Block 2A (Secondary PC)<br/>Part 3: Block 3A (Both Windows PCs)"]
    S4 --> P4["Part 1: Block 1B (Primary Mac)<br/>Part 2: Block 2B (Secondary Mac)<br/>Part 3: Block 3B (Both Macs)"]
```

---

## Part 1: Primary Machine Setup (Creates the Private Repo)

Run **either** Block 1A or Block 1B on your primary machine first. Close Antigravity (UI, IDE, and CLI) completely before running.

### Block 1A: Primary Machine is Windows (PowerShell)

Installs `git` and GitHub CLI (`gh`) if missing, authenticates GitHub over HTTPS, creates a BOM-free allowlist `.gitignore`, hardlinks `GEMINI.md`, and pushes your baseline to a new private `antigravity-sync` repository:

```powershell
if (-not (Get-Command git -ErrorAction SilentlyContinue)) { winget install --id Git.Git -e --source winget }
if (-not (Get-Command gh -ErrorAction SilentlyContinue)) { winget install --id GitHub.cli -e --source winget }
$env:Path = [Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [Environment]::GetEnvironmentVariable("Path", "User")

gh auth status 2>$null
if ($LASTEXITCODE -ne 0) { gh auth login --web --git-protocol https }
gh auth setup-git

$ghUser = gh api user -q .login
$ghEmail = gh api user -q .email
if ([string]::IsNullOrWhiteSpace($ghEmail)) { $ghEmail = "$ghUser@users.noreply.github.com" }
git config --global user.name $ghUser
git config --global user.email $ghEmail

Get-Process -ErrorAction SilentlyContinue | Where-Object { $_.ProcessName -match '^(Antigravity\vert{}agy)$' } | Stop-Process -Force
$ag = "$env:USERPROFILE\.gemini\antigravity"
New-Item -ItemType Directory -Path $ag -Force | Out-Null
Set-Location $ag

git init
git config core.autocrlf false

$ignoreRules = @"
*
!.gitignore
!conversations/
!conversations/**
!brain/
!brain/**
!knowledge/
!knowledge/**
!annotations/
!annotations/**
!skills/
!skills/**
!rules/
!rules/**
!global_workflows/
!global_workflows/**
!GEMINI.md
*.db-wal
*.db-shm
"@
[System.IO.File]::WriteAllText("$ag\.gitignore", $ignoreRules, [System.Text.UTF8Encoding]::new($false))

$parentMd = "$env:USERPROFILE\.gemini\GEMINI.md"
$repoMd = "$ag\GEMINI.md"
if ((Test-Path $parentMd) -and !(Test-Path$repoMd)) {
    New-Item -ItemType HardLink -Path $repoMd -Target$parentMd | Out-Null
}

git add .
git commit -m "Initial Antigravity sync baseline"
git branch -M main
gh repo create antigravity-sync --private --source=. --remote=origin --push
```

### Block 1B: Primary Machine is macOS (Terminal / `zsh`)

Installs GitHub CLI via Homebrew if missing, authenticates GitHub over HTTPS, creates the allowlist `.gitignore`, hardlinks `GEMINI.md`, and pushes your baseline to a new private `antigravity-sync` repository:

```zsh
pkill -x -i "Antigravity" 2>/dev/null || true
pkill -x "agy" 2>/dev/null || true
command -v gh >/dev/null || brew install gh
gh auth status >/dev/null 2>&1 || gh auth login --web --git-protocol https
gh auth setup-git

GH_USER=$(gh api user -q .login)
GH_EMAIL=$(gh api user -q .email)
[ -z "$GH_EMAIL" ] && GH_EMAIL="${GH_USER}@users.noreply.github.com"
git config --global user.name "$GH_USER"
git config --global user.email "$GH_EMAIL"

AG="$HOME/.gemini/antigravity"
mkdir -p "$AG"
cd "$AG"

git init
git config core.autocrlf false

cat << 'EOF' > "$AG/.gitignore"
*
!.gitignore
!conversations/
!conversations/**
!brain/
!brain/**
!knowledge/
!knowledge/**
!annotations/
!annotations/**
!skills/
!skills/**
!rules/
!rules/**
!global_workflows/
!global_workflows/**
!GEMINI.md
*.db-wal
*.db-shm
EOF

if [ -f "$HOME/.gemini/GEMINI.md" ] && [ ! -f "$AG/GEMINI.md" ]; then
    ln -f "$HOME/.gemini/GEMINI.md" "$AG/GEMINI.md"
fi

git add .
git commit -m "Initial Antigravity sync baseline"
git branch -M main
gh repo create antigravity-sync --private --source=. --remote=origin --push
```

---

## Part 2: Secondary Machine Setup (Connects to Existing Repo)

Once Part 1 finishes pushing, run **either** Block 2A or Block 2B on your second machine. Close Antigravity completely before running.

### Block 2A: Secondary Machine is Windows (PowerShell)

```powershell
if (-not (Get-Command git -ErrorAction SilentlyContinue)) { winget install --id Git.Git -e --source winget }
if (-not (Get-Command gh -ErrorAction SilentlyContinue)) { winget install --id GitHub.cli -e --source winget }
$env:Path = [Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [Environment]::GetEnvironmentVariable("Path", "User")

gh auth status 2>$null
if ($LASTEXITCODE -ne 0) { gh auth login --web --git-protocol https }
gh auth setup-git

$ghUser = gh api user -q .login
$ghEmail = gh api user -q .email
if ([string]::IsNullOrWhiteSpace($ghEmail)) { $ghEmail = "$ghUser@users.noreply.github.com" }
git config --global user.name $ghUser
git config --global user.email $ghEmail

Get-Process -ErrorAction SilentlyContinue | Where-Object { $_.ProcessName -match '^(Antigravity\vert{}agy)$' } | Stop-Process -Force
$ag = "$env:USERPROFILE\.gemini\antigravity"
New-Item -ItemType Directory -Path $ag -Force | Out-Null
Set-Location $ag

git init
git config core.autocrlf false
git remote add origin "[https://github.com/$ghUser/antigravity-sync.git](https://github.com/$ghUser/antigravity-sync.git)"
git fetch origin
git checkout -f -B main origin/main

if (Test-Path "$ag\GEMINI.md") {
    New-Item -ItemType HardLink -Path "$env:USERPROFILE\.gemini\GEMINI.md" -Target "$ag\GEMINI.md" -Force | Out-Null
}
```

### Block 2B: Secondary Machine is macOS (Terminal / `zsh`)

```zsh
pkill -x -i "Antigravity" 2>/dev/null || true
pkill -x "agy" 2>/dev/null || true
command -v gh >/dev/null || brew install gh
gh auth status >/dev/null 2>&1 || gh auth login --web --git-protocol https
gh auth setup-git

GH_USER=$(gh api user -q .login)
GH_EMAIL=$(gh api user -q .email)
[ -z "$GH_EMAIL" ] && GH_EMAIL="${GH_USER}@users.noreply.github.com"
git config --global user.name "$GH_USER"
git config --global user.email "$GH_EMAIL"

AG="$HOME/.gemini/antigravity"
mkdir -p "$AG"
cd "$AG"

git init
git config core.autocrlf false
git remote add origin "[https://github.com/$](https://github.com/$){GH_USER}/antigravity-sync.git"
git fetch origin
git checkout -f -B main origin/main

if [ -f "$AG/GEMINI.md" ]; then
    ln -f "$AG/GEMINI.md" "$HOME/.gemini/GEMINI.md"
fi
```

---

## Part 3: Install Sync Commands on Both Machines

Install `agy-pull`, `agy-push`, and `agy-sync` on **every** computer. This leaves the native `agy` CLI untouched while wrapping Git operations with process and file-size safety guards:

```mermaid
flowchart TD
    CMD(["Run agy-pull / agy-push / agy-sync"]) --> PROC{"Is Antigravity<br/>(UI, IDE, or CLI) open?"}
    PROC -- Yes --> WAIT["Prompt: Close Antigravity & press Enter<br/>(or 'q' to abort)"]
    WAIT -- "Press Enter" --> PROC
    WAIT -- "Type 'q'" --> ABORT(["Sync Aborted"])
    PROC -- No --> ACTION{"Which command?"}

    ACTION -- "agy-pull" --> PULL["git pull --rebase --autostash"]
    PULL --> DONE(["Ready to Launch Antigravity"])

    ACTION -- "agy-push / agy-sync" --> DBCHECK{"Any untracked .db<br/>file > 95 MB?"}
    DBCHECK -- Yes --> DBPROMPT{"Add to .gitignore<br/>and untrack? [y/N]"}
    DBPROMPT -- Yes --> IGNORE["Append to .gitignore &<br/>git rm --cached"]
    DBPROMPT -- No --> COMMIT["git add -A && git commit && git push"]
    IGNORE --> COMMIT
    DBCHECK -- No --> COMMIT
    COMMIT --> DONE2(["Synced to GitHub"])
```

### Block 3A: Windows PowerShell Profile (Run on Every Windows Machine)

Installs the functions across both Windows PowerShell 5.1 and PowerShell 7 profile paths:

```powershell
$agyFuncs = @'
function Assert-AntigravityClosed {
    while ($true) {$procs = Get-Process -ErrorAction SilentlyContinue | Where-Object {
            $_.ProcessName -match '^(Antigravity\vert{}agy)$' -or
            ($_.Path -and$_.Path -match '\\Antigravity\\')
        }
        if (-not $procs) { break }

        Write-Host "Antigravity (UI, IDE, or CLI) is currently open." -ForegroundColor Yellow
        $choice = Read-Host "Please close Antigravity completely, then press Enter to continue (or type 'q' to cancel)"
        if ($choice -match '^[Qq]$') {
            Write-Host "Sync aborted." -ForegroundColor Red
            return $false
        }
    }
    return $true
}

function agy-pull {
    if (-not (Assert-AntigravityClosed)) { return }
    $ag = "$env:USERPROFILE\.gemini\antigravity"
    Write-Host "Pulling Antigravity history from Git..." -ForegroundColor DarkCyan
    git -C $ag pull --rebase --autostash
}

function agy-push {
    if (-not (Assert-AntigravityClosed)) { return }
    $ag = "$env:USERPROFILE\.gemini\antigravity"
    $ignoreFile = "$ag\.gitignore"
    $existingIgnores = if (Test-Path $ignoreFile) { Get-Content $ignoreFile } else { @() }
    $utf8NoBom = [System.Text.UTF8Encoding]::new($false)

    Get-ChildItem -Path $ag -Recurse -Filter "*.db" -File | Where-Object { $_.Length -gt 95MB } \vert{} ForEach-Object {$relPath = $_.FullName.Substring($ag.Length + 1).Replace('\', '/')
        if ($existingIgnores -notcontains $relPath) {$sizeMB = [math]::Round($_.Length / 1MB, 1)$ans = Read-Host "Large DB detected: $relPath ($sizeMB MB). Add to .gitignore? [y/N]"
            if ($ans -match '^[Yy]') {
                Write-Host "Excluding $relPath from Git sync..." -ForegroundColor Yellow
                [System.IO.File]::AppendAllText($ignoreFile, "`n$relPath`n", $utf8NoBom)
                $existingIgnores +=$relPath
                git -C $ag rm --cached --quiet --ignore-unmatch "$relPath"
            } else {
                Write-Host "Continuing without ignoring $relPath..." -ForegroundColor DarkGray
            }
        }
    }

    Write-Host "Pushing Antigravity history to Git..." -ForegroundColor DarkCyan
    git -C $ag add -A
    git -C $ag commit -m "Sync Windows $(Get-Date -Format 'yyyy-MM-dd HH:mm')" --quiet 2>$null
    git -C $ag push
}

function agy-sync {
    if (-not (Assert-AntigravityClosed)) { return }
    agy-pull
    agy-push
}
'@

$docs = [Environment]::GetFolderPath("MyDocuments")
@("$docs\WindowsPowerShell\Microsoft.PowerShell_profile.ps1", "$docs\PowerShell\Microsoft.PowerShell_profile.ps1") | ForEach-Object {
    $dir = Split-Path$_
    if (!(Test-Path $dir)) { New-Item -ItemType Directory -Path$dir -Force | Out-Null }
    Set-Content -Path $_ -Value$agyFuncs -Encoding UTF8
}

. $PROFILE
Get-Command agy-pull, agy-push, agy-sync
```

### Block 3B: macOS `zsh` Profile (Run on Every Mac)

Appends the functions to `~/.zshrc` without overwriting existing `PATH` or Homebrew configuration:

```zsh
if ! grep -q "agy-sync()" ~/.zshrc 2>/dev/null; then
cat << 'EOF' >> ~/.zshrc

_agy_check_closed() {
    while pgrep -x -i "Antigravity" >/dev/null 2>&1 || \
          pgrep -x "agy" >/dev/null 2>&1 || \
          pgrep -f "Antigravity\.app/Contents/MacOS" >/dev/null 2>&1 || \
          pgrep -f "\.gemini/bin/agy" >/dev/null 2>&1; do
        printf "Antigravity (UI, IDE, or CLI) is currently open.\n"
        printf "Please close Antigravity completely, then press Enter to continue (or type 'q' to cancel): "
        read -r choice </dev/tty
        if [[ "$choice" =~ ^[Qq]$ ]]; then
            printf "Sync aborted.\n"
            return 1
        fi
    done
    return 0
}

agy-pull() {
    _agy_check_closed || return 1
    local ag="$HOME/.gemini/antigravity"
    echo "Pulling Antigravity history from Git..."
    git -C "$ag" pull --rebase --autostash
}

agy-push() {
    _agy_check_closed || return 1
    local ag="$HOME/.gemini/antigravity"
    local ignore_file="$ag/.gitignore"
    touch "$ignore_file"
    while IFS= read -r filepath; do
        local relpath="${filepath#$ag/}"
        if ! grep -Fxq "$relpath" "$ignore_file"; then
            local size_mb
            size_mb=$(awk "BEGIN {printf \"%.1f\", $(stat -f\%z "$filepath") / 1048576}")
            printf "Large DB detected: %s (%s MB). Add to .gitignore? [y/N] " "$relpath" "$size_mb"
            read -r ans </dev/tty
            if [[ "$ans" =~ ^[Yy]$ ]]; then
                echo "Excluding $relpath from Git sync..."
                printf "\n%s\n" "$relpath" >> "$ignore_file"
                git -C "$ag" rm --cached --quiet --ignore-unmatch "$relpath"
            else
                echo "Continuing without ignoring $relpath..."
            fi
        fi
    done < <(find "$ag" -type f -name "*.db" -size +99614720c)

    echo "Pushing Antigravity history to Git..."
    git -C "$ag" add -A
    git -C "$ag" commit -m "Sync Mac $(date '+%Y-%m-%d %H:%M')" --quiet 2>/dev/null
    git -C "$ag" push
}

agy-sync() {
    _agy_check_closed || return 1
    agy-pull
    agy-push
}
EOF
fi
source ~/.zshrc
type agy-pull agy-push agy-sync
```

---

## Part 4: Daily Workflow & Troubleshooting

```mermaid
sequenceDiagram
    participant PC as Machine A
    participant GH as GitHub (antigravity-sync)
    participant MAC as Machine B

    PC->>GH: agy-pull (before opening Antigravity)
    Note over PC: Work in Antigravity UI / CLI,<br/>then close app completely
    PC->>GH: agy-push (commits & pushes SQLite DBs)

    MAC->>GH: agy-pull (before opening Antigravity)
    Note over MAC: Resume exact same sessions<br/>and skills on Machine B
    MAC->>GH: agy-push (after closing app)
```

### Daily Commands
* **Before launching Antigravity:** Run `agy-pull` so SQLite reads the latest sessions from GitHub.
* **After closing Antigravity:** Quit the Antigravity UI/CLI completely (ensuring SQLite flushes `.db-wal` into `.db`), then run `agy-push` or `agy-sync`.

---

## Cross-OS Project & Chat Handoff (macOS ↔ Windows)

### 1. Why a New Project & Chat Are Needed Across Operating Systems
* An Antigravity chat's workspace and shell working directory are permanently bound to the filesystem path of the OS where the chat was created (for example, `/Users/<username>/Documents/my-app` on macOS vs. `C:\Users\<username>\Documents\my-app` on Windows).
* When you sync that conversation to the opposite OS and try to continue in the same thread, direct file reads/edits using explicit paths may still work, **but all terminal commands fail before the shell can launch (`no such directory`)** because the saved working directory does not exist on the new OS.

```mermaid
flowchart LR
    OLD["Old Synced Chat<br/>(Bound to /Users/you/project)"]
    CLONE["1. Clone / Copy Project Repo<br/>to Local OS Path (C:\\Users\\you\\project)"]
    PROJ["2. Open New Antigravity Project<br/>Pointed at Local OS Path"]
    NEW["3. Start New Chat & Reference<br/>conversation://&lt;old-session-id&gt;"]

    OLD -. "Terminal fails:<br/>no such directory" .- CLONE
    CLONE --> PROJ --> NEW
```

### 2. Reinitiating the Local Environment on the New OS
1. **Clone (or pull) your project repository** onto the new machine:
   * **Windows (PowerShell):**
     ```powershell
     cd "$env:USERPROFILE\Documents"
     git clone [https://github.com/](https://github.com/)<your-username>/<your-project>.git
     ```
   * **macOS (Terminal):**
     ```zsh
     cd "$HOME/Documents"
     git clone [https://github.com/](https://github.com/)<your-username>/<your-project>.git
     ```
2. **Open a new Antigravity project/workspace** pointed at that local folder (`C:\Users\<username>\Documents\<your-project>` on Windows or `/Users/<username>/Documents/<your-project>` on macOS) so terminal commands inherit a valid OS working directory.
3. **Recreate local runtime environments & secrets** (which are excluded from Git):
   * Recreate virtual environments (e.g., on Windows use `py -3 -m venv .venv` and `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`; on macOS use `python3 -m venv .venv` and `./.venv/bin/pip install -r requirements.txt`).
   * Copy or recreate `.env` API keys and warm up any local model caches.

### 3. Reinitiating the Chat Session (Context Handoff Prompt)
Open a **new chat** inside the new OS workspace and paste a short handoff prompt containing three items:
1. **Conversation reference (`conversation://<uuid>`):** Grab the UUID filename from `~/.gemini/antigravity/conversations/` (or mention the previous chat in `@`) so the agent pulls in your prior history and decisions.
2. **Current local file state:** List any recently modified or uncommitted files you brought over.
3. **Immediate next actions:** State the environment setup, test suite, or local server command to run first.

**Example Handoff Prompt:**
> Continuing work from `conversation://fb6b1f7e-fb9c-4949-8d8d-c4f6256d5c1e` in this new Windows workspace (`C:\Users\<user>\Documents\<your-project>`).
>
> **Current state:** All latest changes are cloned locally (including updates to `app/static/index.html`, `app/static/style.css`, `app/static/app.js`, `run.py`, and `app/main.py`).
>
> **Next steps:**
> 1. Create `.venv` and install `requirements.txt`.
> 2. Run the test suite to verify everything passes on Windows.
> 3. Start `run.py` locally so I can preview at `http://localhost:8000`.

---

## Resolving Binary `.db` Merge Conflicts

If you accidentally run Antigravity on two machines before pulling, Git cannot auto-merge binary SQLite files. Pick which machine's version of the conflicted conversation you want to keep (`--ours` keeps your current machine; `--theirs` keeps GitHub's version) and complete the rebase:

```bash
git -C ~/.gemini/antigravity checkout --ours conversations/<conflicted-file>.db
git -C ~/.gemini/antigravity add -A
git -C ~/.gemini/antigravity rebase --continue
agy-push
```

```
