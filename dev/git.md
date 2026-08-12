# Git & GitHub: Core Notes

## 1. Core Differences
*   **Git:** A local tool used to manage your project, track changes, and create saved checkpoints on your personal computer.
*   **GitHub:** A central codebase (database on the internet) where you can upload your code to collaborate with others (the single source of truth).

---

## 2. Global Configuration
Run these commands once to set up your identity and default preferences so Git doesn't keep asking for them.

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global core.editor "code --wait" 
git config --global core.autocrlf input
```
*   **Check configuration:** Use `git config --global -e` to view or edit these settings.
*   **`code --wait`:** Tells Git to open VS Code for resolving issues and makes the terminal wait until you close the editor.

---

## 3. Basic Local Workflow & Statuses
Before Git can track anything, you must initialize it. By default, Git doesn't care about your folder until you give it permission.

*   **Initialize Git:** Click "Initialize Repository" in VS Code, or use `git init`.
*   **File States:**
    *   **Untracked (U):** Git is aware the file exists but isn't managing or tracking its contents.
    *   **Staged/Added (A):** The file is added and Git is now aware of the changes, preparing them for a save.
    *   **Committed:** A saved checkpoint is created.
    *   **Modified (M):** A tracked/committed file has been changed but not yet staged or committed again.

### Core Commands
```bash
# Check the short status of your files (Untracked, Staged, Modified)
git status -s

# View your commit history (saved checkpoints) in a clean, one-line format
git log --oneline

# View history with a visual graph of branches
git log --oneline --graph
```
*   **Note on `git status`:** It only shows files that are *not* committed or have been changed *after* a commit.
*   **Ignoring Files:** Create a `.gitignore` file and type the names of files/folders you don't want Git to track.

---

## 4. Time Travel (Going Back)
If you make a mistake and want to revert to a previous state, you can delete current progress and go back.

```bash
# Erases uncommitted changes and moves the codebase back by 1 commit
git reset --hard HEAD~1
```
*   *Note: `~1` means go back one step. `~2` goes back two steps, etc.*

---

## 5. Branching & Merging
Never write experimental code or new features directly into the `main` branch. Always create a copy (branch).

### Branching Commands
```bash
# See all branches (the one with the * is your active branch)
git branch

# Create a new branch
git branch feature/navbar

# Switch to a specific branch
git switch feature/navbar

# Create a new branch AND switch to it simultaneously
git switch -c feature/add-footer

# Delete a branch (after you are done with it)
git branch -d feature/navbar
```

### Merging
To combine the code from your feature branch back into the main code.
1.  **Always move to the main branch first:** `git switch main`
2.  **Merge the feature branch into main:** `git merge feature/navbar`

### Merge Conflicts
*   **What happens:** Git gets confused if the exact same line of code was altered differently in the two branches being merged.
*   **Resolution:** VS Code will highlight the conflict. You must choose to:
    *   *Accept Current Change* (Main branch's code).
    *   *Accept Incoming Change* (Feature branch's code).
    *   *Accept Both Changes*.
*   After deciding, you must stage the resolved file and commit it.

### Merge Types
*   **Fast-Forward Merge:** No separate merge commit is created. The `HEAD` pointer simply moves forward to the latest commit of the cloned branch.
*   **Three-Way Merge:** Combines the original state, the main branch's new state, and the feature branch's new state into a brand new merge commit.

---

## 6. Stashing
Use stashing when you are working on a branch, have unsaved (uncommitted) changes, and need to switch to another branch without losing your current progress.

```bash
# Saves your uncommitted changes in temporary memory and cleans your working directory
git stash

# Applies the saved changes back to your active branch
git stash apply

# Deletes the stashed changes from memory permanently
git stash clear
```

---

## 7. Collaboration Workflow
The standard process for working with a team.

1.  **Main Developer:** Creates the initial folder, sets up base files (Stage 0), initializes Git, and uploads it to GitHub.
2.  **Add Collaborators:** The main developer adds team members as collaborators on GitHub so they have edit permissions.
3.  **Clone:** Team members download (clone) the Stage 0 code to their local machines.
4.  **Create Branch:** Team members **must** create a new branch for their specific tasks to avoid polluting the `main` code.
5.  **Work & Commit:** Write code in the new branch and commit the changes.
6.  **Push & Merge:** Push the branch to GitHub, inform the team, and the main developer will handle merging it into the central `main` codebase.

### If overridden previous git commit with git add .
- git pull --rebase origin main
- git push origin main

### If overridden with hard reset and want to get back lost work due to hardreset
- git reflog #note the log
- git reset --hard #log
