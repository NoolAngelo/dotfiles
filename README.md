# Dotfiles

Personal macOS terminal and Git setup for Zsh, Ghostty, Starship, and Git.

![Terminal prompt preview](assets/dotfiles-preview.png)

## What's included

- **Ghostty** — Gruvbox Dark Hard, JetBrainsMono Nerd Font, translucent blurred background, persistent windows, clipboard selection, and leader-key shortcuts for tabs, splits, and navigation.
- **Zsh** — useful history and completion settings, optional integrations for installed tools, Git and npm aliases, and `mkcd`, `extract`, and `port` helpers.
- **Starship** — a compact prompt with directory, Git state, Node.js/Python versions, and long-command duration.
- **Git** — LFS filters, main as the default branch, and personal identity settings.
- **Git ignore template** — common editor, build, dependency, and environment-file exclusions.

## Install

Back up any existing files first. These configs target the home-directory locations below:

| Repository file | Install as |
| --- | --- |
| `zshrc/.zshrc` | `~/.zshrc` |
| `zshrc/.zprofile` | `~/.zprofile` |
| `ghostty/config` | `~/.config/ghostty/config` |
| `starship/starship.toml` | `~/.config/starship/starship.toml` |
| `gitconfig/.gitconfig` | `~/.gitconfig` |
| `gitignore/.gitignore_template` | `~/.gitignore_template` |

After backing up existing files, link the configs from this repository:

```sh
mkdir -p ~/.config/ghostty ~/.config/starship
ln -s "$PWD/zshrc/.zshrc" ~/.zshrc
ln -s "$PWD/zshrc/.zprofile" ~/.zprofile
ln -s "$PWD/ghostty/config" ~/.config/ghostty/config
ln -s "$PWD/starship/starship.toml" ~/.config/starship/starship.toml
ln -s "$PWD/gitconfig/.gitconfig" ~/.gitconfig
ln -s "$PWD/gitignore/.gitignore_template" ~/.gitignore_template
```

The Zsh config expects Homebrew at `/opt/homebrew` and adds the Python 3.14 Homebrew path. Vite+ is loaded only when its environment file exists; OpenCode is added from `$HOME/.opencode/bin`.

To use the template as your global ignore file:

```sh
git config --global core.excludesfile ~/.gitignore_template
```

The Git config contains a personal name and email; review `gitconfig/.gitconfig` before linking it on another machine.
