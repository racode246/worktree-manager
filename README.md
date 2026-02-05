# Git Worktree Manager

Simple CLI for managing Git worktrees from a YAML config.

## Requirements

- Python 3
- Git
- `ghq` and `peco` (for interactive selection in `cd` and `remove`)

## Setup

1. Create `worktrees.yml` next to `git-worktree-manager`.
1. Use `worktrees.example.yml` as a template.
1. Add this repo to your `PATH` in `.zshrc`:

```bash
export PATH="/path/to/worktree-manager:$PATH"
```

Example:

```yaml
repos:
  - name: sample-repo
    path: /path/to/your/repo
    worktree_base: /path/to/your/worktrees
    init:
      - mise trust
      - npm install
    merge_base: main
    start_point: main
```

## Usage

```bash
gwm list
gwm list --no-filter
gwm create sample-repo feature/my-branch
gwm remove sample-repo feature/my-branch
gwm remove --interactive
gwm init sample-repo feature/my-branch
gwm cd
```

### Notes

- `list` shows worktrees under `worktree_base` by default. Use `--no-filter` to show all worktrees.
- `cd` and interactive `remove` use `ghq` + `peco`.
- `gwm cd` prints the selected path. To move in the current shell:

```bash
gwmcd() { cd "$(gwm cd)"; }
```
