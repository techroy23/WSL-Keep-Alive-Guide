# WSL Ubuntu Keep-Alive Guide

## Introduction

WSL2 automatically shuts down when idle (default ~1 minute) or when all terminal sessions close. This guide provides practical methods to keep WSL running persistently for background services, development servers, and long-running processes.

## Basic Keep-Alive Method

### dbus-launch
- Starts a background dbus session that keeps WSL alive even after closing the terminal. Requires `sudo apt install dbus` inside WSL.
```powershell
wsl --exec dbus-launch true
```

## Auto-Start on Windows Boot

### Method A: Task Scheduler (Recommended)
- Opens Task Scheduler → Create Basic Task → Set trigger to "At log on" → Action "Start a program" → Use settings above.
```text
Program: wsl.exe
Arguments: --exec dbus-launch true
Trigger: At log on
Run with highest privileges: Yes
```

### Method B: Startup Folder
- Auto-starts WSL hidden at Windows login. The `/b` flag runs without opening a window.
```cmd
:: Create file: %APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup\wslstart.cmd
@start /b wsl --exec dbus-launch true
```

## Advanced Tricks

### .wslconfig Settings
- Global WSL/WSL2 configuration. Apply changes with `wsl --shutdown` then restart.
```ini
:: File location: %USERPROFILE%\.wslconfig
[wsl2]
memory=4GB
processors=2
localhostForwarding=true
guiApplications=true

[experimental]
autoMemoryReclaim=dropCache
sparseVhd=true
```

### vmIdleTimeout
- Attempts to disable idle shutdown. **Warning:** Buggy and inconsistent across Windows versions.
```ini
:: File: %USERPROFILE%\.wslconfig
[wsl2]
vmIdleTimeout=-1
```

### systemd Inside WSL (Best for Services)
- Apply this changes with `wsl --shutdown` then restart.
```ini
# File: /etc/wsl.conf (inside WSL)
[boot]
systemd=true

[network]
generateHosts=true

[user]
default=root
```
```bash
# Enable services to auto-start
sudo systemctl enable docker
sudo systemctl enable postgresql
sudo systemctl enable nginx
```

### Sleep Loop (Simple Keep-Alive)
- Runs a persistent background process. Simple but requires at least one login.
```bash
# Add to ~/.bashrc inside WSL
( nohup sleep infinity > /dev/null 2>&1 & disown )
```

### Run WSL as Windows Service (NSSM)
- Runs WSL as a proper Windows service. Good for production environments.
(script.sh contents)
```bash
#!/bin/bash
# Option 1: dbus-launch (best)
dbus-launch sleep infinity
```
```bash
# Option 2: Simple sleep loop
while true; do sleep 3600; done
```
```bash
# Option 3: Start services + keep alive
service ssh start
service docker start
service postgresql start
sleep infinity
```
```powershell
# Download NSSM from https://nssm.cc/download
nssm install WSL-Service "C:\Windows\System32\wsl.exe" "-d Ubuntu -u root -- /path/to/script.sh"
nssm set WSL-Service Start SERVICE_AUTO_START
nssm start WSL-Service
```

## GitHub Repos

### gardengim/keepwsl (155 stars)
- https://github.com/gardengim/keepwsl
- Systemd service that keeps WSL alive. Requires `systemd=true` in `/etc/wsl.conf`.
```bash
# Install inside WSL
sh -c "curl -sS https://raw.githubusercontent.com/gardengim/keepwsl/main/install.sh | sh"
systemctl --user enable --now keepwsl
```

### troytse/wsl-autostart (389 stars)
- https://github.com/troytse/wsl-autostart
- Auto-starts Linux services on Windows boot via VBS scripts.

### sirredbeard/wslinternals (90 stars)
- https://github.com/sirredbeard/wslinternals
- CLI tool for managing WSL startup behavior.
```bash
# Install via winget
winget install sirredbeard.wslinternals

# Commands
wslctl enable <distro>    # Start on Windows boot
wslctl disable <distro>   # Disable auto-start
wslctl restart <distro>   # Restart in background
```

## Related Resources
- [NSSM - Non-Sucking Service Manager](https://nssm.cc/)