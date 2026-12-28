# VS Code Configurations

Personal VS Code settings, keybindings, tasks, and snippets.

## Installation (Linux)

```bash
BASE="https://raw.githubusercontent.com/cipherswami/dotfiles/main/vsconfigs"
DIR="$HOME/.config/Code/User"

mkdir -p "$DIR/snippets"

curl -fsSL "$BASE/settings.json" -o "$DIR/settings.json"
curl -fsSL "$BASE/keybindings.json" -o "$DIR/keybindings.json"
curl -fsSL "$BASE/tasks.json" -o "$DIR/tasks.json"

for file in c cpp html python rust; do
  curl -fsSL "$BASE/snippets/$file.json" -o "$DIR/snippets/$file.json"
done
```

## Installation (Windows PowerShell)

```powershell
$BASE = "https://raw.githubusercontent.com/cipherswami/dotfiles/main/vsconfigs"
$DIR = "$env:APPDATA\Code\User"

New-Item -ItemType Directory -Force "$DIR\snippets" | Out-Null

Invoke-WebRequest "$BASE/settings.json" -OutFile "$DIR\settings.json"
Invoke-WebRequest "$BASE/keybindings.json" -OutFile "$DIR\keybindings.json"
Invoke-WebRequest "$BASE/tasks.json" -OutFile "$DIR\tasks.json"

foreach ($file in @("c", "cpp", "html", "python", "rust")) {
  Invoke-WebRequest "$BASE/snippets/$file.json" -OutFile "$DIR\snippets\$file.json"
}
```
