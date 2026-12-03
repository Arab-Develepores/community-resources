# Git & GitHub: From First Commit to Pull Request

Git and GitHub are related, but they are not the same thing.

- **Git** is a version-control system. It records changes to files so you can review history, restore earlier versions, and work on separate branches.
- **GitHub** is an online platform that hosts Git repositories and adds collaboration features such as Issues and Pull Requests.

You can use Git without GitHub. GitHub uses Git to manage repository history.

## 1. Understand the basic workflow

Imagine you are building a small Python project. You edit `main.py`, test it, and want to save a checkpoint.

The usual cycle is:

1. Edit files.
2. Review what changed.
3. Stage the changes.
4. Commit a snapshot with a useful message.
5. Push the commit to a remote repository when you want to share it.

Git does not automatically save every edit. A commit is a checkpoint you create deliberately.

## 2. Install and configure Git

Install Git from the official website: https://git-scm.com/downloads

Set the name and email that will appear in your commits:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Check the configuration:

```bash
git config --global --list
```

Use an email you are comfortable associating with your commits. GitHub also lets you use a private noreply email.

## 3. Create or download a repository

To start tracking a local project folder:

```bash
cd my-project
git init
```

`git init` creates the hidden `.git` directory that stores the repository history. It does not upload anything to the internet.

To download an existing repository:

```bash
git clone https://github.com/USERNAME/REPOSITORY.git
cd REPOSITORY
```

Cloning downloads the project and its Git history.

## 4. Understand status, staging, and commits

Check the current state:

```bash
git status
```

Git shows files that are untracked, modified, staged, or unchanged.

Stage one file:

```bash
git add main.py
```

Stage all changes in the current directory:

```bash
git add .
```

Review what is staged:

```bash
git diff --staged
```

Create a commit:

```bash
git commit -m "Add input validation"
```

A good commit message describes the change, not just the fact that you changed something.

Examples:
- `Add password validation`
- `Fix total price calculation`
- `Document installation steps`

View a compact history:

```bash
git log --oneline
```

**Important distinction:** `git add` stages changes; `git commit` records the staged snapshot in your local history. Neither command uploads the project to GitHub.

## 5. Use branches to work safely

A branch is a separate line of development. It lets you work on a feature without immediately changing the main branch.

Create and switch to a branch:

```bash
git switch -c add-login-page
```

After making and committing changes, switch back:

```bash
git switch main
```

List branches:

```bash
git branch
```

Branch names should describe the work, such as `fix-login-error` or `add-search`.

## 6. Connect a local repository to GitHub

Create an empty repository on GitHub, then connect it:

```bash
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git remote -v
```

Upload your current branch:

```bash
git push -u origin main
```

The `-u` option sets the upstream branch so later pushes can usually use:

```bash
git push
```

If your default branch has a different name, use that branch name instead of `main`.

## 7. Get updates from GitHub

Download and integrate remote changes:

```bash
git pull
```

`git pull` generally performs a fetch followed by an integration step. If you only want to download information about remote changes without integrating them yet:

```bash
git fetch
```

Before starting work, it is often useful to switch to the branch you intend to update and pull the latest changes.

## 8. Contribute to someone else's project with a Fork

A **Fork** is your own GitHub copy of another person's repository. It is useful when you do not have permission to push directly to the original project.

Typical contribution process:

1. Open the project's GitHub page.
2. Select **Fork** to create your copy.
3. Clone your fork to your computer.
4. Create a branch for your change.
5. Edit and test the files.
6. Commit and push the branch to your fork.
7. Open a **Pull Request** from your fork to the original repository.
8. Respond to review feedback if needed.

A Pull Request proposes changes. The project maintainers review it and decide whether to merge it.

## 9. Resolve a simple merge conflict

A conflict can happen when Git cannot automatically combine two sets of edits to the same part of a file.

When it happens:

1. Run `git status` to identify conflicted files.
2. Open each file and look for conflict markers.
3. Decide which content should remain.
4. Remove the conflict markers.
5. Test the result.
6. Stage the resolved file and commit the resolution.

Do not delete conflict markers blindly; they separate competing versions that need a human decision.

## 10. Avoid common mistakes

- **Committing secrets:** Never commit passwords, API keys, tokens, or private `.env` files.
- **One huge commit:** Prefer small commits that each explain one logical change.
- **Working directly on main:** Use a feature branch for changes that need review.
- **Pushing without checking:** Run `git status` and review staged changes before committing.
- **Confusing Git and GitHub:** Git is the version-control tool; GitHub hosts repositories and collaboration workflows.

## Mini practice task

Create a folder called `git-practice` and:

1. Initialize Git in it.
2. Add a file named `README.md`.
3. Write one sentence in the file.
4. Stage and commit it.
5. Create a branch named `add-description`.
6. Add another sentence and commit it.
7. Switch back to `main` and inspect the file.

Try to explain what changed when you switched branches.

## Official learning resources

- Git documentation: https://git-scm.com/doc
- Git Book: https://git-scm.com/book/en/v2
- GitHub Docs: https://docs.github.com/
- GitHub Skills: https://skills.github.com/

---

*Arab Developers — Learn. Build. Connect.*
