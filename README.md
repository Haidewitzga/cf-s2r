# cf-s2r

> Short project description goes here.

This README describes **how we work together with Git and GitHub**. Read it once completely,
then use the [Daily quick guide](#daily-quick-guide) every time you sit down to work.

---

## Table of contents

1. [The workflow in one picture](#the-workflow-in-one-picture)
2. [The golden rules](#the-golden-rules)
3. [One-time setup](#one-time-setup)
4. [Daily quick guide](#daily-quick-guide)
5. [Pull requests and reviews](#pull-requests-and-reviews)
6. [Merge conflicts: avoiding and fixing them](#merge-conflicts-avoiding-and-fixing-them)
7. [Naming conventions](#naming-conventions)
8. [Protecting `main` with a GitHub ruleset](#protecting-main-with-a-github-ruleset)
9. [Cheat sheet](#cheat-sheet)

---

## The workflow in one picture

```
main  ──●───────────●─────────────●──────────●──►   (always working, "production")
         \         ↑ PR           ↑ PR       ↑ PR
          \        │              │          │
anna/login ●──●──●─┘              │          │
                                  │          │
ben/save-file       ●──●──●──●────┘          │
                                             │
anna/settings-page            ●──●──●────────┘
```

- **`main`** is our production branch. It should always build and run.
  **Nobody commits directly to `main`.**
- For **every task** (feature, bug fix, experiment) you create a **new, short-lived branch** from
  the latest `main`.
- When the task is done, you open a **Pull Request (PR)** on GitHub. A teammate takes a quick look,
  then it gets merged into `main`, and the branch is deleted.
- Then you start the next task with a fresh branch.

### Why a branch per *task* and not one permanent branch per *person*?

A permanent "my branch" slowly drifts away from `main` over weeks. The longer two branches
live apart, the bigger and more painful the merge conflicts get. Small branches that live for
a few hours to a few days merge cleanly almost every time. You still have "your own" branches –
they're just named after you **and** the task, e.g. `anna/login-screen`.

---

## The golden rules

1. **Never commit directly to `main`.** Always work on your own branch.
2. **One branch = one task.** Keep it small. If a branch lives longer than ~3 days, it's too big –
   split the task.
3. **Pull `main` before you start, and bring it into your branch often** (at least once per day you work).
4. **Commit small and often**, with clear messages. Push at the end of every session, even if
   unfinished – then your work is backed up and others can see it.
5. **Talk to each other.** Say what you're working on (e.g. in a GitHub Issue or your chat) so two
   people don't edit the same file/feature at the same time.
6. **Don't push build output or personal settings** (`bin/`, `obj/`, `.vs/`, …). The `.gitignore`
   takes care of this – don't override it.
7. **Never use `force push`** on shared branches, and never rewrite history that's already pushed.

---

## One-time setup

### 1. Get access
The repo owner invites everyone: GitHub → repo → **Settings → Collaborators → Add people**.
Accept the invitation in your e-mail / GitHub notifications.

### 2. Tell Git who you are
Only once per computer (terminal / Git Bash / Developer PowerShell):

```bash
git config --global user.name "Your Name"
```

```bash
git config --global user.email "you@example.com"
```

Use the same e-mail as your GitHub account (or your GitHub `noreply` address).

### 3. Clone the repository

**Visual Studio**
1. In the start window choose **Clone a repository** (or menu **Git → Clone Repository…**).
2. Repository location: `https://github.com/Haidewitzga/cf-s2r`
3. Choose a local folder → **Clone**. Sign in to GitHub if asked.

**Terminal**
```bash
git clone https://github.com/Haidewitzga/cf-s2r.git
```

### Visual Studio windows you will use

| Window | How to open | What for |
|---|---|---|
| **Git Changes** | **View → Git Changes** (`Ctrl+0, Ctrl+G`) | See changed files, commit, fetch / pull / push |
| **Git Repository** | **View → Git Repository** (`Ctrl+0, Ctrl+R`) | See branches & history, merge branches |
| **Branch picker** | Bottom-right corner of the status bar | Switch / create branches quickly |

---

## Daily quick guide

### ▶ Starting a session

**Step 1 – Go to `main` and get the newest version**

| Visual Studio | Terminal |
|---|---|
| Branch picker (bottom right) → select **main** | `git switch main` |
| Git Changes window → **Pull** (↓ arrow) | `git pull` |

**Step 2a – Starting a *new* task? Create a new branch from `main`**

| Visual Studio | Terminal |
|---|---|
| **Git → New Branch…** → name e.g. `anna/login-screen`, *Based on*: `main`, keep **Checkout branch** ticked → **Create** | `git switch -c anna/login-screen` |

**Step 2b – Continuing an *existing* task? Switch to your branch and bring in the newest `main`**

| Visual Studio | Terminal |
|---|---|
| Branch picker → select your branch | `git switch anna/login-screen` |
| **Git Repository** window → right-click **main** (under *Branches*) → **Merge 'main' into 'anna/login-screen'** | `git merge main` |

If there are conflicts, see [Merge conflicts](#merge-conflicts-avoiding-and-fixing-them).

### ✎ While working

Commit whenever you finish a small, meaningful step (e.g. "button works", "fixed crash on empty input").

| Visual Studio | Terminal |
|---|---|
| Git Changes window → check the changed files → write a message → **Commit All** | `git add .` then `git commit -m "Add login button"` |
| (Optional) Only some files: click **+** next to a file to stage it → **Commit Staged** | `git add path/to/file` then `git commit -m "..."` |

Before committing, **look at the list of changed files**. If something is there that you didn't mean
to change, right-click it → **Undo Changes** (terminal: `git restore <file>`).

### ■ Ending a session

**Push your branch** – always, even if the task isn't finished yet.

| Visual Studio | Terminal |
|---|---|
| Git Changes window → **Push** (↑ arrow). The first push of a new branch publishes it to GitHub. | First time: `git push -u origin anna/login-screen` – afterwards just `git push` |

### ✔ Task finished?

1. Bring in the newest `main` one last time (Step 2b above), make sure it still builds and runs, push.
2. Open a **Pull Request** (next section).
3. After it's merged: switch to `main`, pull, and start your next task with a **new** branch.
   Delete the old local branch (Branch picker / Git Repository window → right-click branch → **Delete**,
   terminal: `git branch -d anna/login-screen`).

---

## Pull requests and reviews

A Pull Request (PR) is a request: *"please merge my branch into `main`"*. It's where the team
looks at the changes before they reach `main`.

### Opening a PR
- **Easiest:** after pushing, open the repo on GitHub. A yellow bar appears:
  **"anna/login-screen had recent pushes – Compare & pull request"** → click it.
  Otherwise: **Pull requests → New pull request** → *base:* `main`, *compare:* your branch.
- In Visual Studio you can also click **Create a Pull Request** in the Git Changes window right after pushing.
- Write a short title and describe **what** you changed and **how to test it**.
- Add a teammate as **Reviewer** (right side).

### Reviewing a PR
- Open the PR → **Files changed** tab. Read the changes, leave comments on lines if something is unclear.
- Optionally test it: in Visual Studio, **Fetch**, then switch to that branch and run the project.
- **Review changes → Approve** (or **Request changes** with an explanation).

### Merging a PR
- Once approved, the **author** clicks **Merge pull request** (we recommend **Squash and merge**:
  all commits of the branch become one clean commit on `main`).
- Click **Delete branch** afterwards.
- Everyone else: next time you start a session, you'll get these changes with **Pull** on `main`.

---

## Merge conflicts: avoiding and fixing them

A conflict happens when two branches changed **the same lines** of the same file. Git can't know
which version is right, so it asks you.

### How to avoid them
- **Small, short-lived branches** (merge within a few days).
- **Merge `main` into your branch often** – small conflicts are easy, big ones are painful.
- **Coordinate**: don't let two people work on the same file / feature at the same time. Use GitHub
  Issues to assign tasks.
- **Don't reformat or rename** whole files "on the side". If you need a big cleanup, do it in its
  own branch, merge it quickly and tell the others.
- **Don't commit generated files** (`bin/`, `obj/`, `.vs/`, `*.user`) – they're covered by `.gitignore`.
- Be careful with **project/solution files** (`.sln`, `.csproj`): when adding new files to the project,
  merge `main` right before and open the PR soon after.

### How to fix them in Visual Studio
1. After a merge with conflicts, the Git Changes window shows **"Merge in progress with conflicts"**
   and lists the files under **Unmerged Changes**.
2. Double-click a file → the **Merge Editor** opens:
   - **Incoming** (left) = the changes coming from `main`
   - **Current** (right) = your changes
   - **Result** (bottom) = what will be saved
3. For each conflict, tick the checkbox of the version you want – or both – or edit the Result directly.
4. Click **Accept Merge**. Repeat for all files.
5. **Build and run** to make sure everything still works.
6. Write a commit message (e.g. "Merge main into anna/login-screen") → **Commit Staged** → **Push**.

**Not sure? Ask the teammate who wrote the other change.** If it gets messy before you commit,
you can cancel the merge: Git Changes → **Abort** (terminal: `git merge --abort`) and you're back
to where you were.

### How to fix them in the terminal
```bash
git merge main
```
Git lists the conflicting files. In each file you'll see markers like:
```
<<<<<<< HEAD
your version
=======
version from main
>>>>>>> main
```
Edit the file so it contains the correct final code and **remove all three marker lines**. Then:
```bash
git add .
```
```bash
git commit
```
```bash
git push
```

---

## Naming conventions

### Branches
`<your-name>/<short-task-description>` – lowercase, words separated with `-`:

- `anna/login-screen`
- `ben/fix-crash-on-startup`
- `anna/refactor-file-loader`

### Commit messages
Short, in present tense, describing **what the commit does**:

- ✅ `Add login button to start page`
- ✅ `Fix crash when file is empty`
- ❌ `stuff`, `changes`, `asdf`, `final version 2`

---

## Protecting `main` with a GitHub ruleset

**Yes, set one up.** A ruleset makes GitHub *enforce* rule #1 ("never commit directly to `main`"),
so nobody can break `main` by accident.

> ⚠️ **Note for private repositories:** On a free personal GitHub account, rulesets (and branch
> protection) are **not enforced on private repositories** – you can create them, but GitHub will show
> a notice that they're inactive. Options:
> - Upgrade the repo owner's account to **GitHub Pro** (free for students via the
>   [GitHub Student Developer Pack](https://education.github.com/pack)), or
> - make the repository **public**, or
> - skip the ruleset and just follow the golden rules carefully.

### How to create it (repo owner)
1. GitHub → repo → **Settings → Rules → Rulesets → New ruleset → New branch ruleset**.
2. **Ruleset name:** `protect-main`
3. **Enforcement status:** `Active`
4. **Target branches → Add target → Include default branch** (that's `main`).
5. Enable these rules:
   - ✅ **Restrict deletions** – nobody can delete `main`.
   - ✅ **Block force pushes** – nobody can overwrite `main`'s history.
   - ✅ **Require a pull request before merging**
     - **Required approvals:** `1` (a teammate must approve each PR)
     - ✅ *Dismiss stale pull request approvals when new commits are pushed* (optional, recommended)
     - ✅ *Require conversation resolution before merging* (optional)
   - Later, once the project has automated tests/builds (GitHub Actions):
     ✅ **Require status checks to pass**.
6. **Bypass list:** leave it empty, so the rules apply to everyone (including the owner).
7. Click **Create**.

From now on, a direct push to `main` is rejected, and the only way into `main` is a reviewed Pull Request.

---

## Cheat sheet

| I want to… | Visual Studio | Terminal |
|---|---|---|
| See which branch I'm on | Status bar, bottom right | `git status` |
| Get the newest changes | Git Changes → **Pull** | `git pull` |
| Only check for new changes | Git Changes → **Fetch** | `git fetch` |
| Switch branch | Branch picker | `git switch <branch>` |
| Create a new branch | **Git → New Branch…** | `git switch -c <name>/<task>` |
| Bring `main` into my branch | Git Repository → right-click `main` → **Merge into current** | `git merge main` (after `git switch main && git pull`) |
| Commit | Git Changes → message → **Commit All** | `git add .` + `git commit -m "..."` |
| Upload my commits | Git Changes → **Push** | `git push` |
| Throw away changes to a file | Right-click file → **Undo Changes** | `git restore <file>` |
| Cancel a merge with conflicts | Git Changes → **Abort** | `git merge --abort` |
| See history | Git Repository window | `git log --oneline --graph` |

**Every session in short:**
`switch to main → pull → switch to / create task branch → merge main → work & commit → push → PR when done`
