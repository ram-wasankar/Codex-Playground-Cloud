# Check out a second branch with a worktree

Open another branch in an adjacent checkout so you can inspect or edit it without interrupting the current branch.

Start with a [fresh lab repository](../../README.md#git-practice-labs), then run these commands.

```sh
printf 'variant=control\n' > app.conf
git add app.conf
git commit -qm 'Record the control variant'

second_checkout=$(mktemp -d)
git worktree add -b feature-variant "$second_checkout"
printf 'variant=treatment\n' > "$second_checkout/app.conf"
git -C "$second_checkout" commit -qam 'Try the treatment variant'

cat app.conf
git -C "$second_checkout" status --short --branch
git worktree list
git worktree remove "$second_checkout"
git show feature-variant:app.conf
```

The original checkout stays on `main` with `variant=control`. The feature branch retains `variant=treatment` after its worktree is removed.
