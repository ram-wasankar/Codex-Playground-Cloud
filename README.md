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
