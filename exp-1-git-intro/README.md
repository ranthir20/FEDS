# Experiment 1: Getting Started with Git & GitHub

## Overview
This experiment focuses on understanding Git as a version control system and exploring how GitHub helps developers maintain and collaborate on software projects.

## Objective
To gain practical experience with Git commands, repository management, version tracking, and basic collaboration workflows.

## Development Environment
- **Version Control:** Git
- **Remote Repository:** GitHub
- **Code Editor:** Visual Studio Code
- **Operating Environment:** macOS Terminal

## Practical Work

### 1. Setting Up Git
Configuring Git with user identity information.
- `git config --global user.name`
- `git config --global user.email`

### 2. Creating and Managing Repositories
Learning how to initialize repositories and track project changes.
- `git init`
- `git status`
- `git add`
- `git commit`

### 3. File Operations
Managing files and directories within a Git repository.
- `git rm`
- `git rm --cached`
- `git rm -r`
- `git mv`

### 4. Working with Git Tags
Creating and managing tags to identify important versions.
- `git tag`
- `git tag -a`
- `git show`
- `git tag -d`

### 5. Temporarily Saving Changes
Using Git Stash to save unfinished work without committing it.
- `git stash`
- `git stash list`
- `git stash pop`
- `git stash apply`
- `git stash drop`
- `git stash clear`

### 6. Exploring Commit History
Inspecting previous commits and tracking file-level changes.
- `git log`
- `git log --oneline`
- `git show`
- `git log -- filename`
- `git log --follow`

### 7. Comparing Changes
Identifying differences between working files, staged changes, and commits.
- `git diff`
- `git diff --staged`
- `git diff HEAD`

### 8. Tracking File Contributions
Using Git Blame to identify the commit associated with individual lines.
- `git blame filename`
- `git blame -L 1,5 filename`

### 9. Accessing Git Documentation
Learning how to access built-in command references.
- `git help`
- `git help commit`
- `git commit -h`

### 10. Branch Management
Creating, renaming, switching, and deleting branches.
- `git branch`
- `git branch feature`
- `git switch feature`
- `git switch -c feature`
- `git branch -m new-name`
- `git branch -d feature`
- `git branch -D feature`

### 11. Integrating Branches
Combining changes from different branches using Git Merge.
- `git merge branch-name`

### 12. GitHub Collaboration Workflow
Understanding how local repositories communicate with remote repositories.
- `git add`
- `git commit`
- `git push`
- `git pull`
- `git fetch`

## Key Takeaways

After completing this experiment, I gained practical understanding of:

- Initializing and configuring Git repositories.
- Tracking project files and maintaining commit history.
- Performing file operations through Git commands.
- Creating tags and temporarily storing unfinished changes.
- Reviewing modifications using Git Diff and Git Blame.
- Managing branches and integrating changes through merging.
- Synchronizing local repositories with GitHub.

## Project Structure

```text
exp-1-git-intro/
│
├── hel.py
├── main.css
└── README.md
```

## Files Description

| File | Purpose |
|---|---|
| `hel.py` | Python practice and experiment file |
| `main.css` | CSS practice file |
| `README.md` | Documentation of Experiment 1 |

---

**Experiment:** 01  
**Subject:** Git and GitHub – Version Control Fundamentals