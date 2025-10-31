# Chrome Apps Manager

A simple bash script to manage Chrome/Chromium web apps as standalone Linux applications.

## Features

- **Add web apps**: Turn any website into a standalone desktop application
- **List apps**: View all installed Chrome web apps
- **Delete apps**: Remove Chrome web apps you no longer need
- **Auto icons**: Automatically downloads favicons for each app
- **Shell completions**: Includes fish and zsh completions
- **Desktop integration**: Apps appear in your application menu

## Installation

### Quick Install

```bash
# Download the script
curl -o ~/.local/bin/chrome-apps https://raw.githubusercontent.com/YOUR_USERNAME/chrome-apps-manager/main/chrome-apps

# Make it executable
chmod +x ~/.local/bin/chrome-apps

# Setup shell completions (optional)
chrome-apps setup-completions
```

### Manual Install

1. Copy `chrome-apps` to `~/.local/bin/` (or any directory in your `$PATH`)
2. Make it executable: `chmod +x ~/.local/bin/chrome-apps`
3. Run `chrome-apps setup-completions` to install shell completions

## Usage

### Add a new Chrome web app

```bash
chrome-apps add "App Name" "https://example.com" "Category"
```

Example:
```bash
chrome-apps add "Notion" "https://notion.so" "Office"
chrome-apps add "GitHub" "https://github.com" "Development"
chrome-apps add "YouTube Music" "https://music.youtube.com" "AudioVideo"
```

Common categories: `Office`, `Graphics`, `Development`, `Utility`, `Network`, `AudioVideo`

### List all installed Chrome web apps

```bash
chrome-apps list
```

### Delete a Chrome web app

```bash
chrome-apps delete app-name
```

Example:
```bash
chrome-apps delete notion
```

### Install default apps (Linear, Figma, ChatGPT)

```bash
chrome-apps install-defaults
```

### Setup shell completions

```bash
chrome-apps setup-completions
```

This will install completions for fish and zsh shells.

## How it works

The script creates `.desktop` files in `~/.local/share/applications/` and downloads favicons to `~/.local/share/icons/`. Each app launches Chrome in app mode using:

```bash
google-chrome-stable --app="https://example.com" --class=AppName
```

This creates a standalone window without the usual browser UI (no address bar, tabs, etc.).

## Requirements

- `google-chrome-stable` or `chromium` browser
- `curl` for downloading icons
- Linux with desktop environment that supports `.desktop` files

## Shell Completions

The script includes smart completions:

- **Fish**: Tab completion for commands, installed apps (for delete), and categories (for add)
- **Zsh**: Similar completions with zsh's completion system

Run `chrome-apps setup-completions` to install them.

## Uninstall

To remove a specific app:
```bash
chrome-apps delete app-name
```

To remove the script:
```bash
rm ~/.local/bin/chrome-apps
rm ~/.config/fish/completions/chrome-apps.fish
rm ~/.local/share/zsh/site-functions/_chrome-apps
```

## License

MIT License - See [LICENSE](LICENSE) file for details

## Contributing

Contributions are welcome! Feel free to:

- Report bugs
- Suggest new features
- Submit pull requests

## Author

Created with Claude Code
