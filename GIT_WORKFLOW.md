# Git Workflow Quick Reference

## Check repository state

```bash
git status
git log --oneline --graph --all
```

## Stage and commit

```bash
git add README.md
git commit -m "docs: update project readme"
```

## Create and switch branches

```bash
git switch -c feature/my-update
# make a change
git add .
git commit -m "docs: describe my update"
```

## Push a branch

```bash
git push -u origin feature/my-update
```

## Merge a branch locally

```bash
git switch main
git pull origin main
git merge feature/my-update
```

## Resolve a merge conflict

1. Run `git status` to identify conflicted files.
2. Open each conflicted file.
3. Find the `<<<<<<<`, `=======`, and `>>>>>>>` markers.
4. Keep the correct combined content and remove all conflict markers.
5. Run `git add <file>`.
6. Run `git commit` to complete the merge.

## Pull request

Push the feature branch to GitHub, open a pull request into `main`, describe the change, review the diff, and merge after review.

> A pull request is a GitHub collaboration feature; a local merge alone does not create a pull request.
