# Complete Git Commands Study Guide

## Table of Contents
1. [Introduction to Git](#introduction)
2. [Git Setup & Configuration](#setup)
3. [Basic Git Workflow](#basic-workflow)
4. [Branching & Merging](#branching)
5. [Remote Repositories](#remote)
6. [Advanced Commands](#advanced)
7. [Undoing Changes](#undoing)
8. [Git Stash](#stash)
9. [Git Tags](#tags)
10. [Collaboration Commands](#collaboration)
11. [Inspection & Comparison](#inspection)
12. [Git Best Practices](#best-practices)

---

## Introduction to Git {#introduction}

**Git** is a distributed version control system that tracks changes in your code. It allows multiple developers to work together and maintains a complete history of all changes.

### Key Concepts
- **Repository (Repo)**: A directory that contains your project files and Git's tracking data
- **Commit**: A snapshot of your project at a specific point in time
- **Branch**: An independent line of development
- **Remote**: A version of your repository hosted on the internet or network
- **Working Directory**: The files you're currently working on
- **Staging Area (Index)**: Where you prepare commits before saving them

---

## Git Setup & Configuration {#setup}

### Installing Git
```bash
# Check if Git is installed
git --version

# Update Git (on Linux/Mac)
sudo apt-get update
sudo apt-get install git
```

### Initial Configuration
```bash
# Set your name (used in commits)
git config --global user.name "Your Name"

# Set your email
git config --global user.email "your.email@example.com"

# Set default branch name to 'main'
git config --global init.defaultBranch main

# Set default text editor
git config --global core.editor "code"  # VS Code
git config --global core.editor "vim"   # Vim

# View all configurations
git config --list

# View specific configuration
git config user.name

# Edit config file directly
git config --global --edit
```

### Configuration Levels
- `--system`: Applies to all users on the computer
- `--global`: Applies to all repositories for current user
- `--local`: Applies only to the current repository (default)

---

## Basic Git Workflow {#basic-workflow}

### Creating a Repository

```bash
# Initialize a new Git repository
git init

# Initialize with specific branch name
git init -b main

# Clone an existing repository
git clone <repository-url>

# Clone into a specific folder
git clone <repository-url> <folder-name>

# Clone only the latest commit (shallow clone)
git clone --depth 1 <repository-url>
```

### Checking Status

```bash
# Check the status of your files
git status

# Short status format
git status -s
```

### Adding Files (Staging)

```bash
# Add a specific file to staging area
git add filename.txt

# Add multiple files
git add file1.txt file2.txt

# Add all files in current directory
git add .

# Add all files in repository
git add -A

# Add files interactively (choose what to stage)
git add -i

# Add only modified and deleted files (not new files)
git add -u
```

### Committing Changes

```bash
# Commit staged changes with a message
git commit -m "Your commit message"

# Commit with multi-line message
git commit -m "Title" -m "Description"

# Add and commit in one step (only for tracked files)
git commit -am "Your message"

# Amend the last commit (change message or add files)
git commit --amend -m "New message"

# Amend without changing message
git commit --amend --no-edit

# Create an empty commit
git commit --allow-empty -m "Empty commit"
```

### Viewing History

```bash
# View commit history
git log

# One line per commit
git log --oneline

# Show last N commits
git log -n 5

# Show commits with file changes
git log --stat

# Show commits with actual changes
git log -p

# Graphical representation
git log --graph --oneline --all

# Show commits by specific author
git log --author="John"

# Show commits in date range
git log --since="2 weeks ago" --until="yesterday"

# Show commits affecting a specific file
git log -- filename.txt
```

### Viewing Differences

```bash
# Show unstaged changes
git diff

# Show staged changes
git diff --staged
# or
git diff --cached

# Show changes between commits
git diff commit1 commit2

# Show changes in a specific file
git diff filename.txt

# Show word-level differences
git diff --word-diff
```

---

## Branching & Merging {#branching}

### Branch Management

```bash
# List all local branches
git branch

# List all branches (local and remote)
git branch -a

# List remote branches only
git branch -r

# Create a new branch
git branch branch-name

# Create and switch to new branch
git checkout -b branch-name
# or (newer syntax)
git switch -c branch-name

# Switch to existing branch
git checkout branch-name
# or
git switch branch-name

# Rename current branch
git branch -m new-branch-name

# Rename a different branch
git branch -m old-name new-name

# Delete a branch (safe - only if merged)
git branch -d branch-name

# Force delete a branch
git branch -D branch-name

# Delete remote branch
git push origin --delete branch-name
```

### Merging

```bash
# Merge branch into current branch
git merge branch-name

# Merge with commit message
git merge branch-name -m "Merge message"

# Merge without fast-forward (always create merge commit)
git merge --no-ff branch-name

# Abort a merge in progress
git merge --abort

# Continue merge after resolving conflicts
git merge --continue
```

### Merge Conflicts

When conflicts occur:
1. Git marks conflicts in files with `<<<<<<<`, `=======`, `>>>>>>>`
2. Edit files to resolve conflicts
3. Remove conflict markers
4. Stage resolved files: `git add filename`
5. Complete merge: `git commit`

```bash
# See which files have conflicts
git status

# Use merge tool
git mergetool
```

---

## Remote Repositories {#remote}

### Managing Remotes

```bash
# List remote repositories
git remote

# List with URLs
git remote -v

# Add a remote repository
git remote add origin <repository-url>

# Add another remote
git remote add upstream <repository-url>

# Show remote details
git remote show origin

# Rename a remote
git remote rename old-name new-name

# Remove a remote
git remote remove remote-name

# Change remote URL
git remote set-url origin <new-url>
```

### Fetching & Pulling

```bash
# Fetch changes from remote (doesn't merge)
git fetch

# Fetch from specific remote
git fetch origin

# Fetch specific branch
git fetch origin branch-name

# Fetch all remotes
git fetch --all

# Pull changes (fetch + merge)
git pull

# Pull from specific remote and branch
git pull origin main

# Pull with rebase instead of merge
git pull --rebase

# Pull and prune deleted remote branches
git pull --prune
```

### Pushing

```bash
# Push to remote repository
git push

# Push to specific remote and branch
git push origin branch-name

# Push and set upstream
git push -u origin branch-name

# Push all branches
git push --all

# Push tags
git push --tags

# Force push (dangerous - overwrites remote)
git push --force

# Safer force push (fails if others pushed)
git push --force-with-lease

# Delete remote branch
git push origin --delete branch-name
```

---

## Advanced Commands {#advanced}

### Rebasing

```bash
# Rebase current branch onto another
git rebase main

# Interactive rebase (last 3 commits)
git rebase -i HEAD~3

# Continue rebase after resolving conflicts
git rebase --continue

# Skip current commit during rebase
git rebase --skip

# Abort rebase
git rebase --abort
```

**Interactive Rebase Options:**
- `pick`: Keep commit as is
- `reword`: Change commit message
- `edit`: Stop to amend commit
- `squash`: Combine with previous commit
- `fixup`: Like squash but discard message
- `drop`: Remove commit

### Cherry Pick

```bash
# Apply specific commit to current branch
git cherry-pick <commit-hash>

# Cherry pick multiple commits
git cherry-pick commit1 commit2

# Cherry pick without committing
git cherry-pick -n <commit-hash>

# Abort cherry pick
git cherry-pick --abort
```

### Submodules

```bash
# Add a submodule
git submodule add <repository-url> path/to/submodule

# Initialize submodules
git submodule init

# Update submodules
git submodule update

# Clone with submodules
git clone --recursive <repository-url>

# Update all submodules to latest
git submodule update --remote
```

---

## Undoing Changes {#undoing}

### Unstaging Files

```bash
# Unstage a file (keep changes)
git reset filename.txt

# Unstage all files
git reset
```

### Discarding Changes

```bash
# Discard changes in working directory
git checkout -- filename.txt

# Discard all changes
git checkout -- .

# Newer syntax
git restore filename.txt
git restore .

# Remove untracked files
git clean -f

# Remove untracked files and directories
git clean -fd

# Preview what will be removed
git clean -n
```

### Reset Commits

```bash
# Undo last commit, keep changes staged
git reset --soft HEAD~1

# Undo last commit, keep changes unstaged
git reset HEAD~1
# or
git reset --mixed HEAD~1

# Undo last commit, discard all changes (DANGEROUS)
git reset --hard HEAD~1

# Reset to specific commit
git reset --hard <commit-hash>

# Reset to remote branch state
git reset --hard origin/main
```

### Revert Commits

```bash
# Create new commit that undoes a commit
git revert <commit-hash>

# Revert without committing
git revert -n <commit-hash>

# Revert multiple commits
git revert commit1 commit2

# Revert a merge commit
git revert -m 1 <merge-commit-hash>
```

---

## Git Stash {#stash}

```bash
# Stash current changes
git stash

# Stash with a message
git stash save "Work in progress"

# Stash including untracked files
git stash -u

# Stash including untracked and ignored files
git stash -a

# List all stashes
git stash list

# Show stash contents
git stash show
git stash show -p  # Show full diff

# Apply most recent stash (keep in stash list)
git stash apply

# Apply specific stash
git stash apply stash@{2}

# Apply and remove from stash list
git stash pop

# Remove specific stash
git stash drop stash@{1}

# Remove all stashes
git stash clear

# Create branch from stash
git stash branch branch-name
```

---

## Git Tags {#tags}

```bash
# List all tags
git tag

# List tags matching pattern
git tag -l "v1.*"

# Create lightweight tag
git tag v1.0.0

# Create annotated tag (recommended)
git tag -a v1.0.0 -m "Version 1.0.0"

# Tag a specific commit
git tag -a v1.0.0 <commit-hash> -m "Message"

# Show tag information
git show v1.0.0

# Push tag to remote
git push origin v1.0.0

# Push all tags
git push --tags

# Delete local tag
git tag -d v1.0.0

# Delete remote tag
git push origin --delete v1.0.0

# Checkout specific tag
git checkout v1.0.0
```

---

## Collaboration Commands {#collaboration}

### Working with Forks

```bash
# Add upstream repository
git remote add upstream <original-repo-url>

# Fetch upstream changes
git fetch upstream

# Merge upstream changes
git merge upstream/main

# Keep fork synchronized
git pull upstream main
git push origin main
```

### Pull Requests (PR) Workflow

```bash
# 1. Create feature branch
git checkout -b feature-branch

# 2. Make changes and commit
git add .
git commit -m "Add new feature"

# 3. Push to your fork
git push origin feature-branch

# 4. Create PR on GitHub/GitLab
# (Done via web interface)

# 5. Update PR with new commits
git push origin feature-branch
```

### Reviewing Changes

```bash
# Fetch PR branch
git fetch origin pull/123/head:pr-123

# Checkout PR branch
git checkout pr-123

# View changes
git diff main...pr-123
```

---

## Inspection & Comparison {#inspection}

### Git Blame

```bash
# Show who changed each line
git blame filename.txt

# Show blame for specific lines
git blame -L 10,20 filename.txt

# Show blame with email
git blame -e filename.txt
```

### Git Show

```bash
# Show commit details
git show <commit-hash>

# Show specific file from commit
git show <commit-hash>:filename.txt

# Show changes in last commit
git show HEAD

# Show changes in previous commit
git show HEAD~1
```

### Git Grep

```bash
# Search for text in tracked files
git grep "search term"

# Search in specific branch
git grep "search term" branch-name

# Show line numbers
git grep -n "search term"

# Count matches
git grep -c "search term"
```

### Git Bisect (Find Bug Introduction)

```bash
# Start bisect
git bisect start

# Mark current commit as bad
git bisect bad

# Mark known good commit
git bisect good <commit-hash>

# Test each commit Git checks out
# Mark as good or bad
git bisect good
# or
git bisect bad

# End bisect
git bisect reset
```

---

## Git Best Practices {#best-practices}

### Commit Message Guidelines

**Format:**
```
<type>: <short summary>

<detailed description>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting changes
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Example:**
```
feat: Add user authentication

Implemented JWT-based authentication system with login
and registration endpoints. Added password hashing using
bcrypt and session management.

Closes #123
```

### General Best Practices

1. **Commit often**: Make small, focused commits
2. **Write clear messages**: Explain what and why, not how
3. **Use branches**: Keep main/master stable
4. **Review before committing**: Use `git diff` to check changes
5. **Pull before push**: Stay updated with remote changes
6. **Don't commit sensitive data**: Use `.gitignore`
7. **Test before committing**: Ensure code works
8. **Use meaningful branch names**: `feature/user-auth`, `bugfix/login-error`

### .gitignore File

Create a `.gitignore` file in your repository root:

```
# Dependencies
node_modules/
vendor/

# Environment variables
.env
.env.local

# Build outputs
dist/
build/
*.log

# IDE files
.vscode/
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db
```

### Common Workflows

**Feature Branch Workflow:**
```bash
git checkout main
git pull origin main
git checkout -b feature/new-feature
# Make changes
git add .
git commit -m "feat: implement new feature"
git push origin feature/new-feature
# Create PR, get review, merge
git checkout main
git pull origin main
git branch -d feature/new-feature
```

**Hotfix Workflow:**
```bash
git checkout main
git checkout -b hotfix/critical-bug
# Fix the bug
git add .
git commit -m "fix: resolve critical bug"
git push origin hotfix/critical-bug
# Fast-track PR and merge
```

---

## Quick Reference Cheat Sheet

| Command | Description |
|---------|-------------|
| `git init` | Initialize repository |
| `git clone <url>` | Clone repository |
| `git status` | Check status |
| `git add <file>` | Stage file |
| `git commit -m "msg"` | Commit changes |
| `git push` | Push to remote |
| `git pull` | Pull from remote |
| `git branch` | List branches |
| `git checkout <branch>` | Switch branch |
| `git merge <branch>` | Merge branch |
| `git log` | View history |
| `git diff` | Show changes |
| `git stash` | Save work temporarily |
| `git reset` | Undo commits |
| `git revert` | Create undo commit |

---

## Additional Resources

- **Official Git Documentation**: https://git-scm.com/doc
- **Interactive Git Tutorial**: https://learngitbranching.js.org
- **GitHub Git Guides**: https://github.com/git-guides
- **Pro Git Book** (Free): https://git-scm.com/book/en/v2

---

**Practice Tips:**
1. Create a test repository and practice commands
2. Try breaking things in a safe environment
3. Use `git help <command>` for detailed help
4. Contribute to open-source projects to gain real experience
5. Draw diagrams to understand branch flows# git-cmds
