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
# Run in Administrator shell
$ProfilePath = $PROFILE.AllUsersAllHosts
New-Item -ItemType Directory -Force -Path (Split-Path $ProfilePath) | Out-Null
curl.exe -fsSL https://raw.githubusercontent.com/cipherswami/dotfiles/main/shell/pwshrc.ps1 -o $ProfilePath
Set-ExecutionPolicy RemoteSigned -Scope LocalMachine
. $ProfilePath
```
