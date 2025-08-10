# Create a comprehensive macOS terminal commands cheatsheet in README format

mac_cheatsheet = """
# 🍏 macOS Terminal Commands Cheatsheet

A collection of commonly used macOS terminal commands for daily development and system management.

---

## 📂 File & Directory Management
| Command | Description |
|---------|-------------|
| `ls` | List files in current directory |
| `ls -la` | List all files with detailed info |
| `pwd` | Show current directory path |
| `cd <path>` | Change directory |
| `mkdir <dir>` | Create a new directory |
| `rm <file>` | Remove a file |
| `rm -rf <dir>` | Force remove directory and its contents |
| `cp <src> <dest>` | Copy file or directory |
| `mv <src> <dest>` | Move or rename file or directory |
| `open <file>` | Open file with default app |
| `open .` | Open current directory in Finder |

---

## 🔍 Search & Find
| Command | Description |
|---------|-------------|
| `find <path> -name "<pattern>"` | Find files by name |
| `grep "<text>" <file>` | Search text in file |
| `grep -r "<text>" <dir>` | Search text recursively |
| `mdfind "<text>"` | Spotlight search via terminal |

---

## 📜 File Viewing & Editing
| Command | Description |
|---------|-------------|
| `cat <file>` | View file content |
| `less <file>` | View file with scroll |
| `head <file>` | Show first 10 lines |
| `tail <file>` | Show last 10 lines |
| `nano <file>` | Edit file in nano |
| `vim <file>` | Edit file in Vim |
| `code <file>` | Open file in VS Code (if installed) |

---

## ⚙️ System Info & Monitoring
| Command | Description |
|---------|-------------|
| `top` | Show active processes |
| `htop` | Interactive process viewer (needs install) |
| `ps aux` | List all running processes |
| `df -h` | Show disk usage |
| `du -sh <dir>` | Show folder size |
| `uptime` | Show system uptime |
| `sw_vers` | Show macOS version |
| `system_profiler SPHardwareDataType` | Show hardware info |
| `pmset -g batt` | Show battery status |

---

## 🌐 Networking
| Command | Description |
|---------|-------------|
| `ifconfig` | Show network interfaces |
| `ipconfig getifaddr en0` | Show local IP for Wi-Fi |
| `ping <host>` | Ping a host |
| `traceroute <host>` | Show route to host |
| `curl <url>` | Fetch content from URL |
| `wget <url>` | Download file from URL (needs install) |
| `netstat -an` | Show network connections |

---

## 📦 Package Management (Homebrew)
| Command | Description |
|---------|-------------|
| `brew install <package>` | Install a package |
| `brew uninstall <package>` | Remove a package |
| `brew update` | Update Homebrew itself |
| `brew upgrade` | Upgrade installed packages |
| `brew list` | List installed packages |

---

## 🔑 Permissions
| Command | Description |
|---------|-------------|
| `chmod +x <file>` | Make file executable |
| `sudo <command>` | Run command as superuser |
| `chown <user>:<group> <file>` | Change file ownership |

---

## 🗜️ Archive & Compression
| Command | Description |
|---------|-------------|
| `zip <file.zip> <files>` | Create ZIP archive |
| `unzip <file.zip>` | Extract ZIP archive |
| `tar -czvf <file.tar.gz> <files>` | Create tar.gz archive |
| `tar -xzvf <file.tar.gz>` | Extract tar.gz archive |

---

## 💻 macOS Specific Shortcuts
| Command | Description |
|---------|-------------|
| `open -a "App Name"` | Open application |
| `defaults write com.apple.finder AppleShowAllFiles YES && killall Finder` | Show hidden files in Finder |
| `defaults write com.apple.finder AppleShowAllFiles NO && killall Finder` | Hide hidden files in Finder |
| `say "Hello"` | Text-to-speech |
| `screencapture <file.png>` | Take a screenshot |
| `caffeinate` | Prevent Mac from sleeping |

---

📌 **Pro Tip:** You can combine commands using `&&` (only run next if previous succeeds) or `;` (run sequentially regardless of success).
"""

# Save the cheatsheet to a file
path_mac = "/mnt/data/macos_cheatsheet.md"
with open(path_mac, "w") as f:
    f.write(mac_cheatsheet)

path_mac
