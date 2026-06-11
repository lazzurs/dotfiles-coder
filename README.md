# dotfiles-coder

An example dotfiles repository used to test [Coder](https://coder.com) dotfiles support.

When applied with `coder dotfiles https://github.com/lazzurs/dotfiles-coder.git`,
Coder clones this repo and symlinks the dotfiles below into `$HOME`.

## Contents

- `.vimrc` — a minimal, sane Vim configuration (symlinked to `~/.vimrc`).

This is intentionally simple as a first test of the dotfiles workflow.
