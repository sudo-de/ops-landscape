# 🌿 Git — Complete Guide

> **Version control. The foundation of all modern software delivery.**  
> Every CI/CD pipeline, every GitOps system, every team workflow starts here.  
> Without Git, there is no collaboration, no rollback, no deployment history.

---

## 📖 Table of Contents

- [Why Git Matters](#-why-git-matters)
- [How to Think About Git](#-how-to-think-about-git)
- [The Foundation](#-the-foundation)
  - [First-Time Setup](#1-first-time-setup)
  - [The Three Areas of Git](#2-the-three-areas-of-git)
  - [Starting a Repository](#3-starting-a-repository)
  - [The Daily Workflow](#4-the-daily-workflow)
  - [Branching — Working in Parallel](#5-branching--working-in-parallel)
  - [Reading History](#6-reading-history)
  - [The .gitignore File](#7-the-gitignore-file)
  - [Beginner Project](#-beginner-project)
- [The Operator Level](#-the-operator-level)
  - [Rewriting History](#1-rewriting-history)
  - [Stashing — Save Work in Progress](#2-stashing--save-work-in-progress)
  - [Cherry-pick — Apply Specific Commits](#3-cherry-pick--apply-specific-commits)
  - [Bisect — Find the Bug-Introducing Commit](#4-bisect--find-the-bug-introducing-commit)
  - [Worktrees — Multiple Branches Simultaneously](#5-worktrees--multiple-branches-simultaneously)
  - [Commit Message Conventions](#6-commit-message-conventions)
  - [Remote Operations](#7-remote-operations)
  - [Advanced Project](#-advanced-project)
- [The Internals Level](#-the-internals-level)
  - [Git Hooks — Automate Everything](#1-git-hooks--automate-everything)
  - [Signed Commits — Verified Identity](#2-signed-commits--verified-identity)
  - [Submodules — Repos Inside Repos](#3-submodules--repos-inside-repos)
  - [Git LFS — Large File Storage](#4-git-lfs--large-file-storage)
  - [Git Internals — How It Actually Works](#5-git-internals--how-it-actually-works)
  - [Team Workflows and Branching Strategies](#6-team-workflows-and-branching-strategies)
  - [Professional Project](#-professional-project)
- [Common Mistakes and How to Fix Them](#-common-mistakes-and-how-to-fix-them)
- [Oh Shit Git — Emergency Recovery](#-oh-shit-git--emergency-recovery)
- [Quick Reference Cheatsheet](#-quick-reference-cheatsheet)
- [Resources](#-resources)

---

## 🌍 Why Git Matters

| Without Git | With Git |
|-------------|----------|
| "Which version is the live one?" | Every deployment is a tagged commit |
| "Who broke this and when?" | git blame and git bisect tell you instantly |
| "I cannot undo this change" | Every commit is reversible |
| "We cannot work on two features at once" | Branches let everyone work in parallel |
| "Our server died and we lost everything" | Code is on every developer machine and remote |

> Git is not just version control. It is the audit log, the collaboration tool, the deployment mechanism, and the disaster recovery system for your code — all in one.

---

## 🧠 How to Think About Git

### The snapshot model

Git does not store diffs (changes). It stores **snapshots** of your entire project at each commit.

```
Commit 1      Commit 2      Commit 3
----------    ----------    ----------
app.js  *     app.js  *     app.js  *   (changed — new snapshot)
index.html *  index.html -> index.html  (unchanged — pointer to Commit 1 copy)
style.css  *  style.css  -> style.css   (unchanged — pointer to Commit 1 copy)

* = new snapshot stored
-> = pointer to previous snapshot (no duplication)
```

This is why Git is fast and efficient. Unchanged files are not copied — just referenced.

### The three areas you must understand

```
Working Directory       Staging Area (Index)      Repository (.git/)
-----------------       --------------------      ------------------
Where you edit files    Where you prepare          Where commits are
                        your next commit           permanently stored

File on disk            git add ->                 git commit ->
                        file queued for commit     snapshot saved forever
```

Think of it like packing a box to ship:
- **Working directory** = your desk (mess is OK here)
- **Staging area** = the box you are carefully packing (only put in what belongs)
- **Repository** = the shipped box (permanent, cannot change it)

### Every commit is a point in time you can return to

```
A -- B -- C -- D -- E   (main branch)
                    ^
                   HEAD (where you are right now)

You can always go back to B:
  git checkout B       # visit B temporarily
  git reset --hard B   # move main back to B permanently
```

---

## 🟢 The Foundation

---

### 1. First-Time Setup

Run these once on a new machine. Git uses this info to tag every commit you make.

```bash
# Your identity — appears in every commit you make
git config --global user.name "Alice Smith"
git config --global user.email "alice@example.com"

# Your preferred editor (for commit messages)
git config --global core.editor vim           # vim
git config --global core.editor nano          # nano (easier for beginners)
git config --global core.editor "code --wait" # VS Code

# Default branch name (modern standard is "main")
git config --global init.defaultBranch main

# Make output easier to read
git config --global color.ui auto
git config --global core.pager less

# View all your settings
git config --list
git config --global --list          # only global settings
git config user.name                # check one specific setting

# Where settings are stored
cat ~/.gitconfig                    # global settings file
cat .git/config                     # per-repo settings (inside the repo)
```

---

### 2. The Three Areas of Git

Before running any command, always know which area you are in:

```bash
git status
```

This shows you exactly what is in each area:

```
On branch main
Your branch is up to date with 'origin/main'.

Changes to be committed:         <- STAGING AREA (ready to commit)
        modified:   app.js

Changes not staged for commit:   <- WORKING DIRECTORY (not yet staged)
        modified:   index.html

Untracked files:                 <- WORKING DIRECTORY (never tracked before)
        new-feature.js
```

**Run git status constantly.** It is the most important command. Before staging, before committing, before pushing — always check status first.

---

### 3. Starting a Repository

```bash
# Option A: Start from scratch (new project)
mkdir myproject
cd myproject
git init
# Creates a .git/ folder — this IS the repository
ls -la .git/     # explore what is inside

# Option B: Clone an existing repo (join a project)
git clone https://github.com/org/repo.git
git clone https://github.com/org/repo.git my-folder    # clone into specific folder
git clone git@github.com:org/repo.git                  # using SSH (no password prompts)

# After cloning:
cd repo
git status                  # always check status first
git log --oneline           # see recent history
git branch -a               # see all branches (local + remote)
```

> SSH vs HTTPS: HTTPS requires you to enter username and password on every push. SSH uses keys so you never type passwords. Set up SSH keys once and forget about authentication forever.

---

### 4. The Daily Workflow

This is what you do every single day. Master this loop first.

```bash
# STEP 1: See what changed
git status                   # what files changed?
git diff                     # show exact changes (unstaged)
git diff --staged            # show staged changes (about to be committed)

# STEP 2: Stage your changes
git add file.txt             # stage one specific file
git add src/                 # stage an entire directory
git add .                    # stage everything in current directory
git add -p                   # interactive staging — choose which parts to stage
                             # very useful: lets you make small, focused commits

# Unstage something (before committing)
git restore --staged file.txt     # modern way (Git 2.23+)
git reset HEAD file.txt           # old way (still works)

# STEP 3: Commit with a good message
git commit -m "feat: add login form validation"
git commit                   # opens your editor for a longer message
git commit -am "fix: typo"   # stage all tracked files AND commit in one step
                             # WARNING: skips staging — use carefully

# STEP 4: Push to remote (share with team)
git push                     # push to default remote and branch
git push origin main         # explicit: push to origin, branch main
git push -u origin feature/login  # push new branch + set upstream tracking

# STEP 5: Pull latest changes from team
git pull                     # fetch from remote + merge into current branch
git pull --rebase            # fetch + rebase instead of merge (cleaner history)
git fetch                    # download changes WITHOUT merging (safe — no file changes)
git fetch origin             # fetch from origin only
```

#### What is the difference between fetch and pull?

```
git fetch:  downloads new commits from remote — does NOT change your files
            safe to run anytime, just updates your local knowledge of remote

git pull:   fetch + merge (or rebase) — DOES change your files
            can create merge commits or conflicts
            runs two operations in one command
```

> Best practice: git fetch then review what changed (git log origin/main), then git merge or git rebase. Safer than a blind git pull.

---

### 5. Branching — Working in Parallel

A branch is just a pointer to a commit. Creating branches is free, fast, and encouraged.

```bash
# See branches
git branch                   # list local branches (* = current)
git branch -a                # list all branches (local + remote)
git branch -v                # list with last commit message

# Create and switch
git branch feature/login     # create branch (stays on current branch)
git checkout feature/login   # switch to it
git checkout -b feature/login  # create AND switch in one command (most common)
git switch -c feature/login  # modern syntax (Git 2.23+)

# Rename current branch
git branch -m new-name

# Work on your branch (same daily workflow)
git add .
git commit -m "feat: add login"

# Merge your branch back to main
git checkout main            # switch to main first
git merge feature/login      # merge feature into main
git merge --no-ff feature/login  # always create merge commit (shows branch existed)
git merge --squash feature/login # squash all branch commits into one

# Delete branch
git branch -d feature/login  # safe delete (will not delete if unmerged)
git branch -D feature/login  # force delete (even if unmerged)
git push origin --delete feature/login  # delete remote branch
```

#### What happens during a merge?

```
Before merge:
  main:           A -- B -- C
  feature/login:        D -- E

After: git checkout main && git merge feature/login

Fast-forward merge (no divergence — just moves the pointer):
  main:           A -- B -- C -- D -- E

Three-way merge (main had new commits too):
  main:           A -- B -- C ----------- M   (M = merge commit)
                                 \       /
  feature/login:          D -- E -/
```

#### Merge conflicts — when the same line was changed in both branches

```bash
# Git tells you there is a conflict:
# CONFLICT (content): Merge conflict in app.js

# Open the conflicted file — git marks conflicts like this:
  const greeting = "Hello";    <- your version (current branch)

# Fix it: decide which version to keep (or combine them)
  const greeting = "Hello";    <- keep this one, delete the markers

# After fixing all conflicts:
git add app.js                 # mark as resolved
git commit                     # complete the merge

# If you want to abort the merge and start over:
git merge --abort
```

---

### 6. Reading History

```bash
# Basic log
git log                        # full log (press q to quit)
git log --oneline              # one line per commit
git log --oneline --graph      # with ASCII branch graph
git log --oneline --graph --all  # show all branches

# Filter history
git log --author="Alice"       # commits by Alice
git log --since="2 weeks ago"  # commits in last 2 weeks
git log --until="2024-01-01"   # commits before a date
git log -- file.txt            # commits that touched file.txt
git log -n 10                  # last 10 commits only
git log -S "function login"    # commits where this string was added or removed

# Inspect a specific commit
git show abc1234               # show commit + diff
git show HEAD                  # show latest commit
git show HEAD~2                # show 2 commits before HEAD

# Compare
git diff                       # working directory vs staging area
git diff --staged              # staging area vs last commit
git diff main..feature/login   # difference between two branches
git diff HEAD~5 HEAD           # last 5 commits of changes

# Who changed what line?
git blame file.txt             # shows who last changed each line and when
git blame -L 10,20 file.txt    # only lines 10 to 20
```

---

### 7. The .gitignore File

The `.gitignore` file tells Git which files to never track. Put it in your project root.

```gitignore
# Dependencies — never commit these (huge, regenerated automatically)
node_modules/
vendor/
.venv/
__pycache__/
*.pyc
*.pyo

# Environment files — NEVER commit these (contain secrets!)
.env
.env.local
.env.production
.env.*.local
*.key
*.pem

# Build output — regenerated from source
dist/
build/
out/
target/
*.class
*.jar

# Logs
*.log
logs/
npm-debug.log*

# OS files
.DS_Store
Thumbs.db
desktop.ini

# IDE files
.vscode/
.idea/
*.swp
*~

# Infrastructure
.terraform/
*.tfstate
*.tfstate.backup
.terraform.lock.hcl

# Test coverage
coverage/
.coverage
htmlcov/
```

> The most important rule: Never commit .env files. They contain API keys, database passwords, and secrets. Once committed and pushed (especially to a public repo), assume the secrets are compromised — rotate them immediately.

```bash
# Check if gitignore is working
git status                      # ignored files will not appear

# Force-check what would be ignored
git check-ignore -v node_modules/   # explains WHY this is ignored

# If you accidentally committed something:
git rm --cached file.txt        # untrack the file (keeps it on disk)
git rm --cached -r node_modules/    # untrack entire directory
git commit -m "chore: remove accidentally committed file"
# Then add it to .gitignore so it does not happen again
```

---

### 🎯 Beginner Project

Set up a new project with proper Git configuration:

```bash
#!/bin/bash
# project-init.sh — Initialize a new project with proper Git setup

PROJECT_NAME="$1"

if [ -z "$PROJECT_NAME" ]; then
  echo "Usage: ./project-init.sh my-project-name"
  exit 1
fi

mkdir "$PROJECT_NAME"
cd "$PROJECT_NAME"
git init

cat > .gitignore << 'EOF'
node_modules/
.env
.env.*
*.log
dist/
build/
.DS_Store
__pycache__/
*.pyc
.terraform/
*.tfstate
coverage/
EOF

cat > README.md << EOF
# $PROJECT_NAME

## Setup

## Usage

## Contributing
EOF

git add .
git commit -m "chore: initial project setup"

echo "Project '$PROJECT_NAME' initialized!"
echo "Next: git remote add origin https://github.com/YOUR_ORG/$PROJECT_NAME.git"
echo "Then: git push -u origin main"
```

---

## 🟡 The Operator Level

---

### 1. Rewriting History

> The golden rule: Only rewrite history on commits that have NOT been pushed to a shared remote. Once pushed and others have pulled, rewriting history forces them to deal with conflicts.

#### git rebase — replay commits on a new base

```bash
# The problem rebase solves:
# main:     A -- B -- C -- D
# feature:       E -- F
# feature was created from B, but main has moved to D.

# Solution: rebase feature onto D
git checkout feature
git rebase main
# Result: E and F are replayed on top of D
# Cleaner than a merge commit — linear history

# If conflicts during rebase:
# Fix the conflicted file, then:
git add fixed-file.txt
git rebase --continue       # proceed to next commit
# OR
git rebase --abort          # give up, go back to before rebase
```

#### git rebase -i — interactive rebase (very powerful)

```bash
# Rewrite the last 3 commits
git rebase -i HEAD~3

# Opens an editor showing:
pick abc1234 feat: add login form
pick def5678 fix: typo in login
pick ghi9012 fix: another typo

# Change "pick" to:
# reword  = keep commit but edit the message
# squash  = merge into previous commit (combine into one)
# fixup   = like squash but discard this message
# drop    = delete this commit entirely

# Example: squash the typo fixes into the main commit:
pick abc1234 feat: add login form
squash def5678 fix: typo in login
squash ghi9012 fix: another typo
# Result: 3 commits become 1 clean commit

# Reorder commits (just move the lines up or down)
# Drop a commit (just delete the line or change pick to drop)
```

#### git commit --amend — fix the last commit

```bash
# Fix the commit message of the last commit
git commit --amend -m "feat: add login form with validation"

# Add a forgotten file to the last commit
git add forgotten-file.txt
git commit --amend --no-edit    # keep the same message

# Note: amend creates a NEW commit (different hash). Do not amend pushed commits.
```

#### git reset — undo commits

```bash
# --soft: undo commit, keep changes STAGED
git reset --soft HEAD~1
# Use when: you committed too early and want to add more changes

# --mixed (default): undo commit, keep changes in working directory
git reset HEAD~1
# Use when: you want to redo the commit differently

# --hard: undo commit, DISCARD all changes (dangerous!)
git reset --hard HEAD~1
# Use when: you want to completely undo the last commit and its changes

# Reset to a specific commit
git reset --hard abc1234        # go back to this commit, discard everything after

# Restore one file (undo changes to a specific file)
git restore file.txt            # discard unstaged changes
git restore --staged file.txt   # unstage a file
```

---

### 2. Stashing — Save Work in Progress

Stash temporarily stores your changes so you can switch context and come back.

```bash
# Save current work to stash
git stash                       # stash all changes
git stash push -m "WIP: login form halfway done"   # with description
git stash push -u               # include untracked files too
git stash push -p               # interactive: choose which changes to stash

# List stashes
git stash list
# stash@{0}: WIP on feature/login: abc1234 feat: add form
# stash@{1}: On main: def5678 fix: bug

# Restore from stash
git stash pop                   # restore latest stash AND remove it from list
git stash apply                 # restore latest stash but KEEP it in list
git stash apply stash@{1}       # restore a specific stash

# See what is in a stash
git stash show                  # summary of latest stash
git stash show -p               # full diff of latest stash

# Delete stashes
git stash drop stash@{0}        # delete specific stash
git stash clear                 # delete ALL stashes

# Create a branch from a stash
git stash branch feature/new-branch stash@{0}
```

---

### 3. Cherry-pick — Apply Specific Commits

Cherry-pick copies a commit from one branch and applies it to another.

```bash
# Apply one commit to current branch
git cherry-pick abc1234

# Apply multiple commits
git cherry-pick abc1234 def5678

# Apply a range of commits
git cherry-pick abc1234..ghi9012

# Cherry-pick without committing (just stage the changes)
git cherry-pick abc1234 --no-commit

# If cherry-pick causes conflicts:
git add fixed-file.txt
git cherry-pick --continue
# OR abort:
git cherry-pick --abort
```

When to use cherry-pick:
- A bug fix on a feature branch needs to go to production immediately
- Backporting a fix to an older release branch
- Moving a specific commit from one branch to another

---

### 4. Bisect — Find the Bug-Introducing Commit

git bisect uses binary search to find exactly which commit introduced a bug.

```bash
# Example: "feature X was working 2 weeks ago but now it is broken"

# Step 1: Start bisect
git bisect start

# Step 2: Mark the current state (broken)
git bisect bad                  # current HEAD is broken

# Step 3: Mark a known good state
git bisect good v1.0            # tag that was definitely working
git bisect good abc1234         # or a specific commit hash

# Git checks out the midpoint. You test whether the bug is present:
npm test

# Step 4: Tell git the result
git bisect good                 # this commit is fine
# OR
git bisect bad                  # this commit has the bug

# Repeat until git says: "abc1234 is the first bad commit"

# Step 5: Investigate
git show abc1234                # what changed in this commit?

# Step 6: Clean up
git bisect reset                # return to original HEAD

# POWER MOVE: Automate bisect with a test script
git bisect start
git bisect bad
git bisect good v1.0
git bisect run npm test         # 0 = good, non-zero = bad
# Git finds the offending commit automatically
```

---

### 5. Worktrees — Multiple Branches Simultaneously

Worktrees let you have multiple branches checked out in separate directories simultaneously.

```bash
# Add a worktree for a hotfix branch
git worktree add ../hotfix hotfix/critical-bug

# Now you have:
# /myproject/   <- main working directory (main branch)
# /hotfix/      <- worktree (hotfix/critical-bug branch)
# Work in both simultaneously — no switching needed

# List worktrees
git worktree list

# Remove a worktree when done
git worktree remove ../hotfix

# Create a worktree with a new branch
git worktree add -b feature/new-thing ../new-thing main
```

When to use worktrees:
- Urgent hotfix needed while you are mid-feature (no stashing required)
- Running a long test suite in one branch while working in another
- Reviewing a PR while keeping your own work untouched

---

### 6. Commit Message Conventions

Good commit messages make git log a useful tool. Bad commit messages make history unreadable.

#### The Conventional Commits format

```
type(scope): short description

Optional longer body explaining WHY (not what — the diff shows what)

Optional footer:
  BREAKING CHANGE: what changed and how to migrate
  Closes #123
```

#### Types and when to use them

| Type | When to use | Example |
|------|-------------|---------|
| `feat` | New feature for the user | `feat(auth): add OAuth2 login` |
| `fix` | Bug fix | `fix(api): handle null user response` |
| `chore` | Maintenance, no user impact | `chore(deps): upgrade postgres to 16` |
| `docs` | Documentation only | `docs(readme): update setup instructions` |
| `refactor` | Code restructure, no behaviour change | `refactor(db): extract query builder` |
| `test` | Adding or fixing tests | `test(auth): add login integration tests` |
| `ci` | CI/CD pipeline changes | `ci: add trivy vulnerability scan` |
| `perf` | Performance improvement | `perf(query): add index on user email` |
| `style` | Formatting, whitespace only | `style: run prettier` |
| `revert` | Reverting a previous commit | `revert: feat(auth): add OAuth2 login` |

#### Good vs bad commit messages

```
Bad:
  "fix bug"              <- what bug? where?
  "update"               <- update what?
  "WIP"                  <- never commit this to main
  "asdfgh"               <- not trying

Good:
  "fix(auth): prevent login with expired token"
  "feat(dashboard): add real-time sales chart using websockets"
  "chore(deps): upgrade lodash 4.17.20 to 4.17.21 (security fix CVE-2021-23337)"

Good with body (for complex changes):
  "fix(db): prevent deadlock in concurrent order creation

  When two users create orders simultaneously, the transaction
  lock order was non-deterministic. Fix: always lock tables in
  alphabetical order.

  Fixes #847"
```

---

### 7. Remote Operations

```bash
# See remotes
git remote -v                           # list all remotes with URLs
git remote show origin                  # detailed info about origin

# Add and change remotes
git remote add origin https://github.com/org/repo.git
git remote set-url origin git@github.com:org/repo.git  # change to SSH
git remote rename origin upstream
git remote remove upstream

# Fetch and sync
git fetch origin                        # download all changes from origin
git fetch --all                         # download from all remotes
git fetch --prune                       # also delete refs to deleted remote branches

# Push
git push origin main                    # push main to origin
git push -u origin feature/login        # push and set upstream tracking
git push --force-with-lease             # force push SAFELY (fails if remote has new commits)
git push origin --delete feature/login  # delete remote branch

# Pull strategies
git pull --rebase origin main           # rebase instead of merge (cleaner)
git pull --ff-only                      # only pull if fast-forward is possible (safe)
```

---

### 🎯 Advanced Project

Git workflow automation script:

```bash
#!/bin/bash
# git-feature.sh — Start, work on, and finish feature branches properly

set -euo pipefail
log() { echo "[git-feature] $*"; }
ACTION="${1:-}"; FEATURE="${2:-}"

case "$ACTION" in
  start)
    git checkout main
    git pull --rebase origin main
    git checkout -b "feature/$FEATURE"
    log "Started feature branch: feature/$FEATURE"
    ;;
  sync)
    BRANCH=$(git branch --show-current)
    log "Syncing $BRANCH with main..."
    git fetch origin
    git rebase origin/main
    log "Done. Branch is now up to date with main."
    ;;
  finish)
    BRANCH=$(git branch --show-current)
    log "Preparing $BRANCH for pull request..."
    git fetch origin
    git rebase origin/main
    COMMITS=$(git log --oneline origin/main..HEAD | wc -l | tr -d ' ')
    log "You have $COMMITS commits. Opening interactive rebase..."
    git rebase -i "HEAD~$COMMITS"
    git push -u origin "$BRANCH" --force-with-lease
    log "Branch pushed. Open a PR on GitHub."
    ;;
  cleanup)
    log "Deleting merged branches..."
    git fetch --prune
    git branch --merged main | grep -v "^\* \|main\|master\|develop" | \
      xargs -r git branch -d
    log "Cleanup done."
    ;;
  *)
    echo "Usage:"
    echo "  $0 start <name>   # Start a new feature branch"
    echo "  $0 sync           # Sync current branch with main"
    echo "  $0 finish         # Prepare current branch for PR"
    echo "  $0 cleanup        # Delete merged local branches"
    ;;
esac
```

---

## 🔴 The Internals Level

---

### 1. Git Hooks — Automate Everything

Git hooks are scripts that run automatically at specific points in the Git workflow. They live in `.git/hooks/`.

```bash
ls .git/hooks/
# Files ending in .sample are disabled — remove .sample to enable
```

#### pre-commit — run before every commit

```bash
#!/bin/bash
# .git/hooks/pre-commit
# Runs before a commit is created. Exit non-zero to abort the commit.

set -e
echo "Running pre-commit checks..."

# Run linter
if command -v eslint &>/dev/null; then
  eslint src/ || { echo "ESLint failed. Fix errors before committing."; exit 1; }
fi

# Run tests
if [ -f "package.json" ]; then
  npm test || { echo "Tests failed. Fix tests before committing."; exit 1; }
fi

# Check for secrets
if git diff --staged | grep -qiE "(password|secret|api_key|token)\s*=\s*['\"][^'\"]{8,}"; then
  echo "WARNING: Possible secret detected in staged changes!"
  exit 1
fi

echo "Pre-commit checks passed."
```

```bash
chmod +x .git/hooks/pre-commit
```

#### commit-msg — validate commit message format

```bash
#!/bin/bash
# .git/hooks/commit-msg

COMMIT_MSG=$(cat "$1")
PATTERN="^(feat|fix|chore|docs|refactor|test|ci|perf|style|build|revert)(\(.+\))?: .{1,100}"

if ! echo "$COMMIT_MSG" | grep -qE "$PATTERN"; then
  echo "ERROR: Commit message must follow Conventional Commits format."
  echo "Expected: type(scope): description"
  echo "Example:  feat(auth): add OAuth2 login"
  echo "Types: feat, fix, chore, docs, refactor, test, ci, perf, style, build, revert"
  exit 1
fi
```

#### pre-push — final check before pushing

```bash
#!/bin/bash
# .git/hooks/pre-push

# Do not allow pushing directly to main
BRANCH=$(git branch --show-current)
if [ "$BRANCH" = "main" ] || [ "$BRANCH" = "master" ]; then
  echo "ERROR: Direct push to $BRANCH is not allowed."
  echo "Create a feature branch and open a Pull Request."
  exit 1
fi

# Run full test suite
npm test || { echo "Tests failed. Push aborted."; exit 1; }
```

#### Sharing hooks with the team (Husky for Node.js projects)

```bash
# Hooks in .git/hooks/ are not committed to the repo — they are local only.
# Use Husky to share hooks with the team:

npm install --save-dev husky
npx husky init

# Create .husky/pre-commit (this IS committed to the repo):
npm run lint && npm test

# Create .husky/commit-msg:
npx --no -- commitlint --edit "$1"
```

---

### 2. Signed Commits — Verified Identity

Signed commits prove that a commit was actually made by you.

```bash
# Generate a GPG key
gpg --full-generate-key
# Choose: RSA, 4096 bits

# List your GPG keys
gpg --list-secret-keys --keyid-format LONG
# sec   rsa4096/3AA5C34371567BD2 2024-01-01

# Tell Git which key to use
git config --global user.signingkey 3AA5C34371567BD2

# Enable automatic signing
git config --global commit.gpgsign true

# Sign a single commit manually
git commit -S -m "feat: signed commit"

# Verify signatures in the log
git log --show-signature

# Upload your public key to GitHub:
gpg --armor --export 3AA5C34371567BD2
# GitHub -> Settings -> SSH and GPG keys -> New GPG key -> paste
# Your commits now show a "Verified" badge on GitHub
```

---

### 3. Submodules — Repos Inside Repos

Submodules embed one Git repository inside another.

```bash
# Add a submodule
git submodule add https://github.com/org/library lib/
# Creates .gitmodules file

# Clone a repo that has submodules
git clone https://github.com/org/repo.git
git submodule update --init --recursive

# OR clone with submodules in one command
git clone --recurse-submodules https://github.com/org/repo.git

# Update a submodule to its latest commit
cd lib/
git pull origin main
cd ..
git add lib/
git commit -m "chore: update library submodule to latest"

# Update all submodules at once
git submodule update --remote --merge

# Remove a submodule
git submodule deinit lib/
git rm lib/
rm -rf .git/modules/lib/
git commit -m "chore: remove library submodule"
```

> Submodule gotcha: After cloning, submodules are EMPTY until you run git submodule update --init. After pulling changes that update the submodule pointer, run git submodule update.

---

### 4. Git LFS — Large File Storage

Git is not designed for large binary files (videos, images, ML models). Git LFS stores large files separately and replaces them with small pointer files in the repo.

```bash
# Install Git LFS
git lfs install                           # one-time setup per machine

# Track file types with LFS
git lfs track "*.psd"                     # Photoshop files
git lfs track "*.bin"                     # binary files
git lfs track "*.mp4"                     # videos
git lfs track "models/*.pkl"              # ML models

# Commit .gitattributes (this is what tells LFS what to track)
git add .gitattributes
git commit -m "chore: add git lfs tracking"

# Now add tracked files normally — LFS handles them automatically
git add model.pkl
git commit -m "feat: add trained ML model"
git push                                  # LFS file uploads to LFS storage

# See what LFS is tracking
git lfs ls-files
git lfs track

# Pull LFS files (if they were not downloaded with clone)
git lfs pull
```

---

### 5. Git Internals — How It Actually Works

```bash
# Git stores 4 types of objects in .git/objects/

# 1. BLOB — file contents
#    Every version of every file is a blob
#    Named by the SHA-1 hash of its contents

# 2. TREE — directory listing
#    Points to blobs (files) and other trees (subdirectories)

# 3. COMMIT — snapshot + metadata
#    Points to a tree (root directory snapshot)
#    Points to parent commit(s)
#    Contains: author, committer, message, timestamp

# 4. TAG — annotated tag
#    Points to a commit with extra metadata

# Explore objects
git cat-file -t abc1234    # what type is this object?
git cat-file -p abc1234    # print the contents
git cat-file -p HEAD       # see the current commit object
git cat-file -p HEAD^{tree}  # see the root tree

# Refs — human-readable names for commits
cat .git/HEAD                    # what branch are you on?
cat .git/refs/heads/main         # what commit does main point to?
ls .git/refs/remotes/            # remote tracking refs

# Count objects
git count-objects -v
```

#### The reflog — Git's safety net

```bash
# The reflog records EVERY position HEAD has been at
# Even after reset --hard, rebases, etc. — old commits are still accessible
git reflog

# Output example:
# abc1234 HEAD@{0}: commit: feat: add feature
# def5678 HEAD@{1}: reset: moving to HEAD~1
# ghi9012 HEAD@{2}: commit: bad commit (the one we "deleted")

# Recover a "deleted" commit
git checkout ghi9012          # go to the old commit
git checkout -b recovery      # create a branch to save it
```

---

### 6. Team Workflows and Branching Strategies

#### GitHub Flow (simple — best for most teams)

```
main branch = always deployable
Every change goes through a PR

1. Create branch from main
   git checkout -b feature/login main

2. Make commits
   git commit -m "feat: add login"

3. Open Pull Request
   - Code review happens here
   - CI runs tests automatically

4. Merge PR to main

5. Deploy main immediately
   CI/CD triggers deployment on merge to main
```

#### Git Flow (structured — for versioned releases)

```
Branches:
  main      — production code only (tagged with versions)
  develop   — integration branch (features merged here first)
  feature/* — individual features (branch from develop)
  release/* — release preparation (branch from develop, merge to main + develop)
  hotfix/*  — emergency fixes (branch from main, merge to main + develop)

When to use: libraries, apps with explicit version releases, large teams
```

#### Trunk-Based Development (fast — for CI/CD masters)

```
Everyone commits directly to main (trunk)
OR uses very short-lived feature branches (<1 day)
Feature flags hide incomplete features from users

When to use: experienced teams, strong CI/CD, feature flags in place
```

#### Pull Request best practices

```markdown
## PR Title
feat(auth): add OAuth2 login with Google

## What changed?
Added Google OAuth2 authentication. Users can now sign in with Google.

## Why?
Users were requesting social login. Also reduces password-related support tickets.

## How to test?
1. Start dev server: npm run dev
2. Click "Sign in with Google"
3. Complete OAuth flow
4. Verify you are logged in

## Checklist
- [x] Tests added/updated
- [x] Documentation updated
- [x] No secrets committed
- [x] Follows commit conventions
```

---

### 🎯 Professional Project

Complete Git environment setup with hooks, signing, and aliases:

```bash
#!/bin/bash
# git-setup-pro.sh — Set up professional Git environment for a project

set -euo pipefail
log() { echo "[git-setup] $*"; }

log "Setting up professional Git environment..."

# 1. Install hooks
mkdir -p .git/hooks

cat > .git/hooks/pre-commit << 'HOOK'
#!/bin/bash
set -e
if [ -f "package.json" ] && command -v npx &>/dev/null; then
  npx eslint src/ --max-warnings=0 || exit 1
fi
if git diff --staged | grep -qiE "(password|secret|api_key|token)\s*=\s*['\"][^'\"]{8,}"; then
  echo "ERROR: Possible secret in staged changes. Aborting."
  exit 1
fi
HOOK
chmod +x .git/hooks/pre-commit

cat > .git/hooks/commit-msg << 'HOOK'
#!/bin/bash
MSG=$(cat "$1")
PATTERN="^(feat|fix|chore|docs|refactor|test|ci|perf|style|build|revert)(\(.+\))?: .{1,100}"
if ! echo "$MSG" | grep -qE "$PATTERN"; then
  echo "ERROR: Commit message must follow: type(scope): description"
  echo "Types: feat fix chore docs refactor test ci perf style build revert"
  exit 1
fi
HOOK
chmod +x .git/hooks/commit-msg

cat > .git/hooks/pre-push << 'HOOK'
#!/bin/bash
BRANCH=$(git branch --show-current)
if [[ "$BRANCH" == "main" || "$BRANCH" == "master" ]]; then
  echo "ERROR: Direct push to $BRANCH is not allowed. Use a PR."
  exit 1
fi
[ -f "package.json" ] && npm test
HOOK
chmod +x .git/hooks/pre-push

log "Hooks installed: pre-commit, commit-msg, pre-push"

# 2. Configure useful aliases
git config alias.st "status -sb"
git config alias.lg "log --oneline --graph --all --decorate"
git config alias.unstage "restore --staged"
git config alias.undo "reset --soft HEAD~1"
git config alias.aliases "config --get-regexp alias"

log "Aliases configured: st, lg, unstage, undo, aliases"
log "Setup complete!"
```

---

## ❌ Common Mistakes and How to Fix Them

| Mistake | What goes wrong | Fix |
|---------|----------------|-----|
| Committing to main directly | No review, no rollback point | Create a branch, make a PR |
| `git add .` blindly | Stage things you did not intend (logs, build files) | Review with `git diff --staged` first |
| Committing `.env` or secrets | Secrets exposed (even in private repos) | Use `.gitignore`. If committed: rotate secrets immediately |
| Bad commit messages ("fix", "update") | History is unreadable | Follow Conventional Commits format |
| Rebase shared branches | Team members get history conflicts | Only rebase local commits. Never rebase after pushing to shared branch. |
| Force push to main | Overwrites team commits | Never `git push --force` to shared branches |
| Forgetting to pull before working | Conflict hell when you push | Always `git fetch` before starting new work |
| Giant commits | Hard to review, hard to revert | Small focused commits. One concern per commit. |
| `git reset --hard` without checking reflog | Think you lost work forever | Check `git reflog` — commits are not truly deleted for 30 days |
| Merge conflicts left unresolved | Broken code in repo | Always build and test after resolving conflicts |

---

## 🆘 Oh Shit Git — Emergency Recovery

### "I committed to the wrong branch"

```bash
git branch new-branch           # create branch at current position
git reset --hard HEAD~1         # remove commit from current branch
git checkout new-branch         # go to the branch that has your commit
```

### "I accidentally committed a secret"

```bash
# STEP 1: Rotate the secret immediately (assume it is compromised)

# STEP 2: Remove from history with BFG Repo Cleaner
bfg --replace-text passwords.txt my-repo.git

# OR with git-filter-repo:
pip install git-filter-repo
git filter-repo --path-glob '*.env' --invert-paths

# STEP 3: Force push the cleaned history
git push --force --all
git push --force --tags

# STEP 4: Tell your team: everyone must re-clone the repo
```

### "I ran git reset --hard and lost my work"

```bash
# The commits still exist in the reflog
git reflog                      # find the commit hash before the reset
git checkout -b recovery abc1234  # create branch at the old commit
# Your work is back!
```

### "I want to undo a push to main"

```bash
# Option A: Revert (safe — creates a new commit that undoes the bad one)
git revert abc1234              # creates reverse commit
git push                        # push the revert — no force needed

# Option B: Reset + force push (risky if others have pulled)
git reset --hard abc1234        # go back to before the bad commit
git push --force-with-lease     # force push (fails if someone else pushed since)
```

### "My rebase went wrong"

```bash
git rebase --abort              # cancel the rebase, return to before you started
git reflog                      # find commit before rebase started
git reset --hard HEAD@{N}       # go back to that state
```

### "I need to temporarily undo all my changes"

```bash
git stash                       # save all changes
# do the other thing you needed to do
git stash pop                   # restore your changes
```

---

## ⚡ Quick Reference Cheatsheet

```bash
### SETUP
git config --global user.name "Name"
git config --global user.email "email"
git config --global init.defaultBranch main

### START
git init                         # new repo
git clone URL                    # clone repo
git clone --recurse-submodules URL  # clone with submodules

### STATUS AND DIFF
git status                       # what changed?
git diff                         # unstaged changes
git diff --staged                # staged changes
git log --oneline --graph --all  # visual history

### STAGE AND COMMIT
git add file.txt                 # stage file
git add .                        # stage everything
git add -p                       # interactive staging
git commit -m "type: message"    # commit
git commit --amend               # fix last commit

### BRANCHES
git checkout -b feature/login    # create and switch
git switch -c feature/login      # modern syntax
git merge feature/login          # merge into current
git rebase main                  # rebase onto main

### REMOTE
git remote -v                    # list remotes
git fetch origin                 # download changes (safe, no file changes)
git pull --rebase                # fetch and rebase
git push -u origin feature       # push and set upstream
git push --force-with-lease      # safe force push

### UNDO
git restore file.txt             # discard unstaged changes
git restore --staged file.txt    # unstage
git reset --soft HEAD~1          # undo commit, keep staged
git reset --hard HEAD~1          # undo commit, discard changes
git revert abc1234               # undo a specific commit safely (creates new commit)

### STASH
git stash                        # save WIP
git stash pop                    # restore WIP
git stash list                   # list stashes

### HISTORY TOOLS
git blame file.txt               # who changed what line?
git bisect start                 # binary search for bug-introducing commit
git cherry-pick abc1234          # apply specific commit to current branch
git reflog                       # see all HEAD positions — for recovery

### HOOKS
# .git/hooks/pre-commit          # runs before every commit
# .git/hooks/commit-msg          # validates commit message
# .git/hooks/pre-push            # runs before every push

### EMERGENCY
git rebase --abort               # cancel rebase
git merge --abort                # cancel merge
git cherry-pick --abort          # cancel cherry-pick
git reflog                       # find lost commits (nothing is truly deleted)
```

---

## 📚 Resources

| Resource | Type | Level |
|----------|------|-------|
| [Pro Git Book](https://git-scm.com/book) | Free book — the definitive reference | All levels |
| [Oh Shit, Git!](https://ohshitgit.com) | Quick fixes for common mistakes | Beginner |
| [Learn Git Branching](https://learngitbranching.js.org) | Interactive visual game | Beginner–Advanced |
| [Conventional Commits](https://www.conventionalcommits.org) | Commit message specification | Advanced |
| [Git Hooks reference](https://githooks.com) | All available hooks | Advanced |
| [BFG Repo Cleaner](https://rtyley.github.io/bfg-repo-cleaner/) | Remove secrets from history | Advanced |
| [Trunk Based Development](https://trunkbaseddevelopment.com) | TBD workflow explained | Advanced |
| [A Successful Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/) | Git Flow explained | Advanced |

---

*Built for DevOps engineers*

*Git is not just a tool. It is a time machine, an audit log, and a collaboration protocol. The engineers who truly understand it never lose work and never fear deployments.*