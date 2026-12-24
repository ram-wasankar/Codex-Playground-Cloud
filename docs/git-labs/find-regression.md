# Find the first bad commit with bisect

Give Git a known good commit, a known bad tip, and a repeatable test that returns success for a good state.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'stable\n' > behavior.txt
git add behavior.txt
git commit -qm 'Record stable behavior'
git tag known-good

printf 'Initial setup\n' > notes.txt
git add notes.txt
git commit -qm 'Add setup notes'

printf 'broken\n' > behavior.txt
git commit -qam 'Introduce the regression'

printf 'Follow-up notes\n' >> notes.txt
git commit -qam 'Extend setup notes'

git bisect start HEAD known-good
git bisect run grep -qx stable behavior.txt
git bisect reset
```

Git identifies the commit titled `Introduce the regression`. The reset ends the bisect and returns you to `main`.
