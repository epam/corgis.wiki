This page describes general guidelines for developing.

## Patterns in `.gitignore`

- Ignore patterns should be as precise as possible
- Directory patterns should use a trailing slash `/`

The aim of this guideline is to make easier to understand what is being ignored.

## Delete source branches

When merging a pull request,
the source branch will be deleted.
This will help to keep the repository lean.

![Setting merge delete branch](images/settings-merge-delete-branch.png)
