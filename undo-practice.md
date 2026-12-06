# Undo practice notes

## Reset vs revert
- `git reset --soft HEAD~1` undid my local scratch commit and kept the file staged.
- `git revert` added a new commit that undoes "Refactor add (introduces a bug)" and kept the original in the log.

## Reflog
- Deleted the `experiment` branch, found its tip in `git reflog`, and put it back as `recovered`.

## Cherry-pick
- Copied the hotfix commit onto `release-1.x` with `git cherry-pick`.
