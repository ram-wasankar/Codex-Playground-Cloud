# Resolve a merge conflict

Make two branches change the same setting, then resolve the resulting conflict by choosing a value and recording the result.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'timeout=10\n' > app.conf
git add app.conf
git commit -qm 'Set the initial timeout'

git switch -qc feature-timeout
printf 'timeout=20\n' > app.conf
git commit -qam 'Set the feature timeout'

git switch -q main
printf 'timeout=30\n' > app.conf
git commit -qam 'Update the main timeout'

if git merge feature-timeout; then
  printf 'Expected a merge conflict\n' >&2
  exit 1
fi
git diff --name-only --diff-filter=U

printf 'timeout=30\n' > app.conf
git add app.conf
git commit -qm 'Resolve the timeout conflict'
git status --short
```

Git reports `app.conf` as unmerged before the resolution. After the merge commit, the working tree is clean and the file contains `timeout=30`. To abandon a merge while it is still in progress, run `git merge --abort`.
