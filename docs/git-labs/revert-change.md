# Revert a committed change

Use a revert commit to undo a change on a branch whose history may already be shared.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'debug=false\n' > app.conf
git add app.conf
git commit -qm 'Disable debug mode by default'

printf 'debug=true\n' > app.conf
git commit -qam 'Enable debug mode'
original=$(git rev-parse HEAD)

git revert --no-edit "$original"
cat app.conf
git log --oneline -3
```

The configuration returns to `debug=false`. The log retains both the original change and the new revert commit.
