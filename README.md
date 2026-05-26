# macOS terminal setup (Loki Nguyen)

Setup terminal đẹp, nhanh, gọn cho macOS từ đầu. Stack hiện tại:

- **Terminal**: [Ghostty](https://ghostty.org) (GPU, native macOS)
- **Shell**: zsh + [Oh My Zsh](https://ohmyz.sh)
- **Prompt**: [Starship](https://starship.rs) — preset Catppuccin Mocha-themed pastel powerline, 1 dòng
- **Font**: JetBrainsMono Nerd Font
- **Theme**: Catppuccin Mocha (đồng bộ terminal + bat + starship)
- **CLI tools**: eza (`ls`), bat (`cat`), fzf, zoxide
- **Plugins zsh**: zsh-autosuggestions, zsh-syntax-highlighting

Screenshot prompt:

```
 …/chatbot_legal  main ❯ ll
```

---

## Setup từ đầu trên macOS mới

### 1. Cài Homebrew

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Sau khi xong, thêm brew vào PATH theo hướng dẫn cuối output (thường là `eval "$(/opt/homebrew/bin/brew shellenv)"`).

### 2. Cài terminal app, shell tools, font

```sh
brew install --cask ghostty
brew install --cask font-jetbrains-mono-nerd-font

brew install starship eza bat fzf zoxide
```

### 3. Cài Oh My Zsh

```sh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### 4. Cài plugins zsh

```sh
git clone https://github.com/zsh-users/zsh-autosuggestions \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

git clone https://github.com/zsh-users/zsh-syntax-highlighting \
  ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

### 5. Clone repo này + symlink config

```sh
mkdir -p ~/Documents/WorkSpace/Personal
cd ~/Documents/WorkSpace/Personal
git clone git@github-personal:lokinhh/dotfiles.git
cd dotfiles

# Backup file cũ nếu đã có
mv ~/.zshrc ~/.zshrc.backup 2>/dev/null
mv ~/.config/ghostty/config ~/.config/ghostty/config.backup 2>/dev/null
mv ~/.config/starship.toml ~/.config/starship.toml.backup 2>/dev/null

mkdir -p ~/.config/ghostty

# Symlink (sửa file trong repo = sửa file thật, dễ commit)
ln -sf "$PWD/zshrc" ~/.zshrc
ln -sf "$PWD/starship.toml" ~/.config/starship.toml
ln -sf "$PWD/ghostty/config" ~/.config/ghostty/config
```

> Nếu chỉ muốn copy file thay vì symlink: `cp` thay cho `ln -sf`.

### 6. Khởi động lại shell

Mở Ghostty từ Launchpad. Lần đầu macOS sẽ hỏi quyền — chọn "Open".

```sh
exec zsh
```

Prompt mới sẽ hiện ra dạng `  …/dir   branch ❯ `.

---

## Config files

### `~/.zshrc`

Plugins + starship init + alias eza/bat. Xem [`zshrc`](./zshrc).

Phần quan trọng:

```sh
ZSH_THEME=""                     # Starship lo prompt, không cần OMZ theme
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

Theme Catppuccin Mocha + JetBrainsMono Nerd Font 12pt + opacity 0.95 + blur 20 + cursor bar. Xem [`ghostty/config`](./ghostty/config).

### `~/.config/starship.toml`

Pastel powerline 1 dòng: folder icon → directory → chevron → git icon → branch → chevron → `❯`. Catppuccin Mocha palette (lavender `#cba6f7` cho directory, green `#a6e3a1` cho git). Xem [`starship.toml`](./starship.toml).

---

## Setup cho VS Code / Cursor (optional)

Nếu dùng integrated terminal của VS Code / Cursor, set font Nerd Font để icon starship hiển thị đúng.

`~/Library/Application Support/Code/User/settings.json` và `~/Library/Application Support/Cursor/User/settings.json`:

```json
{
  "terminal.integrated.fontFamily": "JetBrainsMono Nerd Font",
  "terminal.integrated.fontSize": 12,
  "terminal.integrated.smoothScrolling": true
}
```

---

## Verify

Mở Ghostty và kiểm tra từng cái:

```sh
# Shell + prompt
echo $SHELL                     # /bin/zsh
starship --version              # 1.25.x

# Terminal
echo $TERM_PROGRAM              # ghostty

# Font (Ghostty Cmd+, mở settings, thử gõ  → )
ls ~/Library/Fonts | grep -i jetbrains

# Aliases
type ll                         # ll: aliased to eza -lh --icons --git ...
type cat                        # cat: aliased to bat --paging=never

# Nerd font icon render
echo "   "
```

Nếu icon ra ô vuông → font chưa load. Đóng terminal app, mở lại.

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

Sửa config trên máy:

```sh
cd ~/Documents/WorkSpace/Personal/dotfiles
# sửa file (do đã symlink, sửa ở repo = sửa file thật)
git add -A
git commit -m "tweak starship: <gì đó>"
git push
```

Trên máy macOS mới hoặc thứ 2:

```sh
cd ~/Documents/WorkSpace/Personal/dotfiles
git pull
```

Symlink tự refresh, shell mới sẽ thấy thay đổi.
