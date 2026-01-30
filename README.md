# FreeRDP Patched - Workspace Switching

Patched version of FreeRDP 3.5.1 allowing Linux workspace switching with **Ctrl+Alt+Arrow** even in fullscreen mode.

## Problem Solved

By default, FreeRDP captures all keyboard input in fullscreen mode. The `Ctrl+Alt+Left/Right` combinations are intercepted by the RDP protocol and don't allow switching workspaces on the Linux host system.

This patch detects these combinations and executes `xdotool` to switch workspaces locally.

## Prerequisites

```bash
sudo apt install xdotool
```

## Installation

### Option 1: .deb Package (recommended)

```bash
# Uninstall existing versions
sudo apt remove freerdp2-x11 freerdp3-x11

# Install the patched package
sudo dpkg -i xfreerdp-patched_3.5.1-workspace-1_amd64.deb
```

### Option 2: Compile from Source

```bash
# Install dependencies
sudo apt install git cmake build-essential libssl-dev libx11-dev libxext-dev \
    libxinerama-dev libxcursor-dev libxkbfile-dev libxv-dev libxi-dev \
    libxdamage-dev libxrandr-dev libxrender-dev libasound2-dev libpulse-dev \
    libcups2-dev libusb-1.0-0-dev libxcb-xkb-dev libxkbcommon-dev \
    libxkbcommon-x11-dev libcairo2-dev uuid-dev libswscale-dev libavcodec-dev \
    libavutil-dev libkrb5-dev xsltproc docbook-xsl

# Clone FreeRDP
git clone --depth 1 --branch 3.5.1 https://github.com/FreeRDP/FreeRDP.git freerdp-src
cd freerdp-src

# Apply the patch
patch -p1 < ../workspace-switch.patch

# Compile
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Release -DWITH_X11=ON -DWITH_PULSE=ON -DWITH_CUPS=ON -DWITH_PCSC=OFF
make -j$(nproc)

# Install
sudo apt remove freerdp2-x11 freerdp3-x11
sudo make install
```

## Usage

```bash
# Launch an RDP connection
/usr/local/bin/xfreerdp /v:server:3389 /u:username /p:password /f /dynamic-resolution /sound /clipboard

# In fullscreen mode, use:
# - Ctrl+Alt+Left Arrow: previous workspace
# - Ctrl+Alt+Right Arrow: next workspace
```

## Files

| File | Description |
|------|-------------|
| `xfreerdp-patched_3.5.1-workspace-1_amd64.deb` | Ready-to-install Debian package |
| `workspace-switch.patch` | Patch for FreeRDP 3.5.1 |
| `freerdp-src/` | FreeRDP source code with patch applied |

## Uninstall

```bash
sudo dpkg -r xfreerdp-patched
```

## Technical Notes

- The patch modifies `client/X11/xf_keyboard.c`
- It reads key state directly from X11 (`ControlMask`, `Mod1Mask`) to avoid timing issues
- It uses `xdotool set_desktop --relative` to switch workspaces
- The keyboard is temporarily ungrabbed (`xf_ungrab`) during the switch

## Limitations

- Requires `xdotool` to be installed
- Only works under X11 (not Wayland)
- Workspace cycling behavior depends on your window manager (Cinnamon, GNOME, etc.)

## License

FreeRDP is licensed under Apache 2.0. This patch is provided as-is.
