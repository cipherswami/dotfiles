# Shell Configurations

Bash, Zsh, and PowerShell configurations.

## Bash

```bash
curl -fsSL https://raw.githubusercontent.com/cipherswami/dotfiles/main/shellrcs/bashrc.sh -o ~/.bashrc
source ~/.bashrc
```

## Zsh

```bash
curl -fsSL https://raw.githubusercontent.com/cipherswami/dotfiles/main/shellrcs/zshrc.sh -o ~/.zshrc
source ~/.zshrc
```

## PowerShell

```powershell
New-Item -ItemType Directory -Force -Path (Split-Path $PROFILE) | Out-Null
curl.exe -fsSL https://raw.githubusercontent.com/cipherswami/dotfiles/main/shellrcs/pwshrc.ps1 -o $PROFILE
. $PROFILE
```
