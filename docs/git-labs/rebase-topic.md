# Rebase a local topic branch

Replay a local topic commit onto an updated main branch, then inspect how the branch history changed.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'service=checkout\n' > app.conf
git add app.conf
git commit -qm 'Create app configuration'

git switch -qc feature-timeout
printf 'timeout=20\n' >> app.conf
git commit -qam 'Add timeout setting'
old_topic=$(git rev-parse HEAD)

git switch -q main
printf 'Latest setup instructions\n' > notes.txt
git add notes.txt
git commit -qm 'Update setup instructions'

git switch -q feature-timeout
git rebase main
git log --oneline --graph --all
```

The feature commit has a new ID and now sits directly above the updated `main` tip. Both the timeout setting and the new setup instructions are present.
