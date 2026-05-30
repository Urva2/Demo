# Git & GitHub Basics

## What is GitHub?

GitHub is a cloud-based platform that helps developers store, manage, and collaborate on code.  
It uses Git, a version control system, to track changes in projects over time.  
Developers can work together on the same repository without overwriting each other's work.  
GitHub makes it easier to share projects, contribute to open-source software, and maintain code history.  
It also provides features like Issues, Projects, Pull Requests, and GitHub Pages.  
Students and professionals use GitHub to showcase their projects and portfolios.  
Many companies review GitHub profiles during internships and job placements.  
In short, GitHub is the central hub for modern software development.

---

## Basic Git Commands

| Command | Description |
|----------|------------|
| `git clone <repo-url>` | Copy a repository from GitHub to your local machine |
| `git status` | Check the current state of your repository |
| `git add .` | Stage all modified files for commit |
| `git commit -m "message"` | Save changes with a descriptive message |
| `git push` | Upload local commits to GitHub |
| `git pull` | Fetch and merge latest changes from GitHub |
| `git branch` | View or manage branches |
| `git switch <branch>` | Switch to another branch |

### Example Workflow

```bash
git clone https://github.com/user/project.git
git status
git add .
git commit -m "Added login feature"
git push
```

---

## Advanced Git Commands

| Command | Description |
|----------|------------|
| `git merge <branch>` | Combine changes from another branch |
| `git branch -d <branch>` | Delete a branch after work is completed |
| `git rebase <branch>` | Reapply commits on top of another branch |
| `git reset --soft HEAD~1` | Undo last commit but keep changes |
| `git revert <commit-id>` | Safely undo a commit by creating a new commit |
| `git log --oneline` | View compact commit history |
| `git stash` | Temporarily save uncommitted changes |
| `git remote -v` | View configured remote repositories |

### Example Advanced Commands

```bash
git merge feature-login

git branch -d feature-login

git rebase main

git stash

git log --oneline

git remote -v
```

---

### Key Takeaway

Git helps you track and manage code changes, while GitHub helps you store, collaborate, and share projects efficiently. Together, they form the foundation of modern software development.
