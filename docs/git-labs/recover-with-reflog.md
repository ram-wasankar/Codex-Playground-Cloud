# Recover a locally abandoned commit

Use the local reflog to create a reference to a commit after moving the current branch tip back one step.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'Before the experiment\n' > notes.txt
git add notes.txt
git commit -qm 'Record initial notes'

printf 'New observation\n' >> notes.txt
git commit -qam 'Record the new observation'

git reset --soft HEAD^
git reflog -3
git branch recovered-notes 'HEAD@{1}'
git show recovered-notes:notes.txt
```

The recovered branch includes `New observation`. The soft reset keeps the observation staged in the current checkout, so the exercise also shows that the branch tip and index can differ.
