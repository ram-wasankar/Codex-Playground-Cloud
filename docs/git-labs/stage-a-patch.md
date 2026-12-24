# Stage selected edits from one file

Use patch staging when one file contains changes for two different commits. The fixture places the edits far enough apart to produce separate hunks.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
{
  printf 'timeout=10\n'
  seq 1 12
  printf 'retries=0\n'
} > app.conf
git add app.conf
git commit -qm 'Record defaults'

sed -e 's/timeout=10/timeout=20/' -e 's/retries=0/retries=1/' app.conf > app.next
mv app.next app.conf

git add -p app.conf
git diff --cached -- app.conf
git diff -- app.conf
```

Answer `y` for the timeout hunk and `n` for the retries hunk. The staged diff then contains only the timeout change, and the working-tree diff shows the retry change.
