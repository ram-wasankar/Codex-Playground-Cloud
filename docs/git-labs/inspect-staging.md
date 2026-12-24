# Inspect staged and unstaged edits

Review the working tree and the index separately before committing. This example stages one configuration change and leaves a second one in the working tree.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'timeout=10\n' > app.conf
git add app.conf
git commit -qm 'Set the initial timeout'

printf 'timeout=20\n' > app.conf
git add app.conf
printf 'timeout=30\n' > app.conf

git diff -- app.conf
git diff --cached -- app.conf
git status --short
```

The working-tree diff shows 20 changing to 30. The staged diff shows 10 changing to 20. The status is `MM app.conf`, which means both versions differ.
