# macOS terminal setup (Loki Nguyen)

A clean, fast, minimal terminal setup for macOS. Current stack:

- **Terminal**: [Ghostty](https://ghostty.org) (GPU, native macOS)
- **Shell**: zsh + [Oh My Zsh](https://ohmyz.sh)
- **Prompt**: [Starship](https://starship.rs) — single-line pastel powerline themed with Catppuccin Mocha
- **Font**: JetBrainsMono Nerd Font
- **Theme**: Catppuccin Mocha (terminal + bat + starship all matching)
- **CLI tools**: eza (replaces `ls`), bat (replaces `cat`), fzf, zoxide
- **zsh plugins**: zsh-autosuggestions, zsh-syntax-highlighting

Prompt preview:

```
 …/chatbot_legal  main ❯ ll
```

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
alias ll='eza -lh --icons --git --group-directories-first --header'
alias la='eza -la --icons --git --group-directories-first --header'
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
