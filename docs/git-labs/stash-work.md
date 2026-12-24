# Set aside work with a stash

Save tracked and untracked edits temporarily, then restore them on the same branch.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'threshold=10\n' > app.conf
git add app.conf
git commit -qm 'Set the initial threshold'

printf 'threshold=20\n' > app.conf
printf 'Compare both thresholds\n' > notes.txt

git stash push -u -m 'Threshold experiment'
git status --short
git stash list

git stash pop
git status --short
```

The working tree is clean while the stash is saved. After a successful pop, `app.conf` is modified and `notes.txt` is untracked again.
