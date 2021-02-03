This page describes general guidelines for developing.

## Closing an issue within a commit message

By prefacing your commits with `Fixes`, `Fixed`, `Fix`, `Closes`, `Closed`, or `Close` when the commit is merged into main, it will also automatically close the issue.

See https://guides.github.com/features/issues/ for more details.

## Patterns in `.gitignore`

- Ignore patterns should be as precise as possible
- Directory patterns should use a trailing slash `/`

The aim of this guideline is to make easier to understand what is being ignored.

## Delete source branches

When merging a pull request,
the source branch will be deleted.
This will help to keep the repository lean.

This has been already setup project wide:

![Setting merge delete branch](images/settings-merge-delete-branch.png)
