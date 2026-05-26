<h1 align="center">macOS terminal setup</h1>

<p align="center">
  <em>A clean, fast, single-line terminal setup for macOS — Ghostty + Starship + zsh, Catppuccin Mocha all the way down.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS">
  <img src="https://img.shields.io/badge/Ghostty-282A2E?style=for-the-badge&logo=apple-terminal&logoColor=white" alt="Ghostty">
  <img src="https://img.shields.io/badge/Starship-DD0B78?style=for-the-badge&logo=starship&logoColor=white" alt="Starship">
  <img src="https://img.shields.io/badge/zsh-1A1A1A?style=for-the-badge&logo=zsh&logoColor=white" alt="zsh">
  <img src="https://img.shields.io/badge/Catppuccin-Mocha-CBA6F7?style=for-the-badge&labelColor=1E1E2E" alt="Catppuccin Mocha">
  <img src="https://img.shields.io/badge/JetBrains_Mono-NF-FF318C?style=for-the-badge&logo=jetbrains&logoColor=white" alt="JetBrainsMono Nerd Font">
</p>

<p align="center">
  <img src="./assets/after-starship.png" alt="Starship prompt with eza" width="780">
</p>

---

## What's inside

- **Terminal**: [Ghostty](https://ghostty.org) — GPU-accelerated, native macOS
- **Shell**: zsh + [Oh My Zsh](https://ohmyz.sh)
- **Prompt**: [Starship](https://starship.rs) — single-line pastel powerline, Catppuccin Mocha palette
- **Font**: JetBrainsMono Nerd Font
- **Theme**: Catppuccin Mocha (terminal + bat + starship all matching)
- **CLI tools**: [eza](https://eza.rocks) (replaces `ls`), [bat](https://github.com/sharkdp/bat) (replaces `cat`), [fzf](https://github.com/junegunn/fzf), [zoxide](https://github.com/ajeetdsouza/zoxide)
- **zsh plugins**: [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions), [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting)

Prompt at a glance:

```
 …/chatbot_legal  main ❯ ll
```

### Before / after

<table>
  <tr>
    <th width="50%">Before — Powerlevel10k</th>
    <th width="50%">After — Starship (this setup)</th>
  </tr>
  <tr>
    <td><img src="./assets/before-p10k.png" alt="Before: Powerlevel10k"></td>
    <td><img src="./assets/after-starship.png" alt="After: Starship + eza"></td>
  </tr>
  <tr>
    <td>Multi-segment prompt, dense, time module always visible. Heavy visual weight.</td>
    <td>Two segments only — directory + git branch — plus a clean <code>❯</code> on the same line. Color-coded <code>eza ll</code> with icons and git status.</td>
  </tr>
</table>

---

## Fresh macOS setup

### 1. Install Homebrew

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After install, add brew to your PATH per the post-install instructions (usually `eval "$(/opt/homebrew/bin/brew shellenv)"`).

### 2. Install terminal app, CLI tools, and font

```sh
brew install --cask ghostty
brew install --cask font-jetbrains-mono-nerd-font

brew install starship eza bat fzf zoxide
```

### 3. Install Oh My Zsh

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### 4. Install zsh plugins

```sh
git clone https://github.com/zsh-users/zsh-autosuggestions \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

git clone https://github.com/zsh-users/zsh-syntax-highlighting \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

### 5. Clone this repo and symlink the configs

```sh
mkdir -p ~/Documents/WorkSpace/Personal
cd ~/Documents/WorkSpace/Personal
git clone git@github-personal:lokinhh/dotfiles.git
cd dotfiles

# Back up existing configs if any
mv ~/.zshrc ~/.zshrc.backup 2>/dev/null
mv ~/.config/ghostty/config ~/.config/ghostty/config.backup 2>/dev/null
mv ~/.config/starship.toml ~/.config/starship.toml.backup 2>/dev/null

mkdir -p ~/.config/ghostty

# Symlink (editing the repo file = editing the live config — easy to commit)
ln -sf "$PWD/zshrc" ~/.zshrc
ln -sf "$PWD/starship.toml" ~/.config/starship.toml
ln -sf "$PWD/ghostty/config" ~/.config/ghostty/config
```

> Prefer copying instead of symlinking? Replace `ln -sf` with `cp`.

### 6. Launch the new shell

Open Ghostty from Launchpad. macOS will ask for permission on first launch — choose **Open**.

```sh
exec zsh
```

The new prompt should look like `  …/dir   branch ❯ `.

---

## Config files

### `~/.zshrc`

Plugins, starship init, eza/bat aliases. See [`zshrc`](./zshrc).

Key bits:

```sh
ZSH_THEME=""                     # Starship owns the prompt — no OMZ theme
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)

eval "$(starship init zsh)"

alias ls='eza --icons --group-directories-first'
alias ll='eza -lh --icons --git --group-directories-first --header --no-permissions --no-user --no-filesize'
alias la='eza -la --icons --git --group-directories-first --header --no-permissions --no-user --no-filesize'
alias lt='eza --tree --icons --git-ignore --level=2'

alias cat='bat --paging=never'
export BAT_THEME="Catppuccin Mocha"
```

### `~/.config/ghostty/config`

Catppuccin Mocha theme + JetBrainsMono Nerd Font 12pt + opacity 0.95 + blur 20 + bar cursor. See [`ghostty/config`](./ghostty/config).

### `~/.config/starship.toml`

Single-line pastel powerline: folder icon → directory → chevron → git icon → branch → chevron → `❯`. Catppuccin Mocha palette (lavender `#cba6f7` for directory, green `#a6e3a1` for git). See [`starship.toml`](./starship.toml).

---

## VS Code / Cursor (optional)

If you also use the VS Code or Cursor integrated terminal, set the Nerd Font so Starship icons render correctly.

`~/Library/Application Support/Code/User/settings.json` and `~/Library/Application Support/Cursor/User/settings.json`:

```json
{
  "terminal.integrated.fontFamily": "JetBrainsMono Nerd Font",
  "terminal.integrated.fontSize": 12,
  "terminal.integrated.smoothScrolling": true
}
```

---

## Verify

Open Ghostty and check:

```sh
# Shell + prompt
echo $SHELL                     # /bin/zsh
starship --version              # 1.25.x

# Terminal
echo $TERM_PROGRAM              # ghostty

# Font (Ghostty Cmd+, opens settings — try typing  )
ls ~/Library/Fonts | grep -i jetbrains

# Aliases
type ll                         # ll: aliased to eza -lh --icons --git ...
type cat                        # cat: aliased to bat --paging=never

# Nerd font glyph render
echo "   "
```

If the glyphs render as empty boxes, the Nerd Font isn't loaded — quit and reopen the terminal app.

---

## Rollback

```sh
mv ~/.zshrc.backup ~/.zshrc
mv ~/.config/ghostty/config.backup ~/.config/ghostty/config
mv ~/.config/starship.toml.backup ~/.config/starship.toml
brew uninstall starship eza bat
brew uninstall --cask ghostty
exec zsh
```

---

## Update workflow

Edit a config locally:

```sh
cd ~/Documents/WorkSpace/Personal/dotfiles
# edit any file — because it's symlinked, the live config updates instantly
git add -A
git commit -m "tweak starship: <something>"
git push
```

On a new or second macOS machine:

```sh
cd ~/Documents/WorkSpace/Personal/dotfiles
git pull
```

The symlinks pick up the change automatically; new shells see it immediately.
