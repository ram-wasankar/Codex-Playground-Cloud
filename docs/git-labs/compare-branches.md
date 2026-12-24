# Preview a pull request diff

Compare a feature branch with its merge base to see the changes the branch introduces. The example gives both branches a separate commit.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'service=checkout\n' > app.conf
git add app.conf
git commit -qm 'Create app configuration'

git switch -qc feature-timeout
printf 'timeout=20\n' >> app.conf
git commit -qam 'Add timeout setting'

git switch -q main
printf 'Setup notes\n' > notes.txt
git add notes.txt
git commit -qm 'Add setup notes'

git diff main...feature-timeout
git diff --name-only main feature-timeout
```

The three-dot diff contains the feature branch's timeout setting. The two-tip comparison lists both `app.conf` and `notes.txt` because the two branch tips differ in both files.
