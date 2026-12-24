# Codex Playground Cloud

A sandbox for trying branch, pull request, and issue workflows with Codex.

## Try a pull request

Clone the repository and create a branch for the experiment.

```sh
git clone https://github.com/ram-wasankar/Codex-Playground-Cloud.git
cd Codex-Playground-Cloud
git switch -c experiment/my-change
```

After editing the files, inspect the diff, stage the files you intend to include, and push the branch.

```sh
git diff
git add path/to/changed-file
git commit -m "Describe the experiment"
git push -u origin HEAD
```

Open a pull request against `main`. In **Files changed**, check that the diff contains only the intended edits. In the description, record what you tried and what you observed.

## Git practice labs

Each exercise starts in a new temporary Git repository. Run this setup in a terminal before each exercise.

```sh
scratch=$(mktemp -d)
cd "$scratch"
git init -q --initial-branch=main
git config user.name "Playground Lab"
git config user.email "playground@example.invalid"
```

- [Inspect staged and unstaged edits](docs/git-labs/inspect-staging.md)
- [Preview a pull request diff](docs/git-labs/compare-branches.md)
- [Resolve a merge conflict](docs/git-labs/resolve-conflict.md)
- [Revert a committed change](docs/git-labs/revert-change.md)
- [Cherry-pick a standalone fix](docs/git-labs/cherry-pick-fix.md)
- [Set aside work with a stash](docs/git-labs/stash-work.md)
- [Check out a second branch with a worktree](docs/git-labs/parallel-worktrees.md)
- [Recover a locally abandoned commit](docs/git-labs/recover-with-reflog.md)
- [Find the first bad commit with bisect](docs/git-labs/find-regression.md)
- [Rebase a local topic branch](docs/git-labs/rebase-topic.md)
- [Review a rewritten commit with range-diff](docs/git-labs/compare-patches.md)
- [Stage selected edits from one file](docs/git-labs/stage-a-patch.md)
