# Review a rewritten commit with range-diff

Compare two versions of a topic branch after amending a commit. Range-diff shows what changed in the patch series.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'retries=0\n' > app.conf
git add app.conf
git commit -qm 'Set the initial retry count'

git switch -qc feature-retries
printf 'retries=1\nretry_delay=100\nretry_jitter=true\nretry_on=timeout\n' > app.conf
git commit -qam 'Configure retries'
git branch before-review

printf 'retries=2\nretry_delay=100\nretry_jitter=true\nretry_on=timeout\n' > app.conf
git add app.conf
git commit --amend --no-edit -q

git range-diff --creation-factor=120 main..before-review main..feature-retries
```

Range-diff pairs the two versions of `Configure retries` and shows that the proposed retry count changed from one to two. The higher creation factor makes Git more willing to pair these two short patches.
