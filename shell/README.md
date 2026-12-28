# Shell Configurations

Personal shell configurations for various command-line shells.

## Bash

```bash
curl -fsSL https://raw.githubusercontent.com/cipherswami/dotfiles/main/shell/bashrc.sh -o ~/.bashrc
source ~/.bashrc
```

## Zsh

```bash
curl -fsSL https://raw.githubusercontent.com/cipherswami/dotfiles/main/shell/zshrc.sh -o ~/.zshrc
source ~/.zshrc
```

## PowerShell

```powershell
New-Item -ItemType Directory -Force -Path (Split-Path $PROFILE) | Out-Null
curl.exe -fsSL https://raw.githubusercontent.com/cipherswami/dotfiles/main/shell/pwshrc.ps1 -o $PROFILE
. $PROFILE
```
