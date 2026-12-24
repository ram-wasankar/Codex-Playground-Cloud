# Cherry-pick a standalone fix

Bring one independent fix across branches without taking unrelated work from the source branch.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'retries=0\n' > app.conf
git add app.conf
git commit -qm 'Set the initial retry count'

git switch -qc feature-metrics
printf 'Metrics experiment\n' > metrics.txt
git add metrics.txt
git commit -qm 'Start the metrics experiment'

printf 'retries=1\n' > app.conf
git commit -qam 'Retry a transient failure once'
fix=$(git rev-parse HEAD)

git switch -q main
git cherry-pick -x "$fix"
git status --short
git log -1 --format=%B
```

The new commit changes `app.conf` to `retries=1`, carries the source commit reference, and leaves `metrics.txt` on the feature branch.
