
---

# Wayland NVIDIA Fan Toggle

A simple bash script to force manual, 100% fan control on NVIDIA GPUs under Wayland/Hyprland.

Because the proprietary `nvidia-settings` utility relies on an X11 server, Wayland breaks native fan control out of the box. This script uses a secure `xhost` bridge to Xwayland, allowing you to bind a single hotkey that toggles your GPU fans between "Auto" and "Maximum Overdrive" before launching heavy games.

### Security Notice

This workaround requires adding a `NOPASSWD` rule to your sudoers file specifically for the `/usr/bin/nvidia-settings` executable. While highly acceptable for a personal desktop, be aware that this allows your user account to execute this specific binary as root without authentication.

---

## Prerequisites

You need the NVIDIA settings utility, a way to access Xwayland, and a notification daemon. If you are on Arch Linux, install these:

```bash
sudo pacman -S nvidia-settings xorg-xhost libnotify mako

```

*(Note: You can swap `mako` for `dunst` or any other Wayland notification daemon).*

---

## Installation Guide

### Step 1: Enable Coolbits

Even on Wayland, the kernel module looks for an Xorg config on boot to unlock manual fan control.

Create or edit `/etc/X11/xorg.conf.d/20-nvidia.conf` and add the following:

```text
Section "Device"
    Identifier "Nvidia Card"
    Driver "nvidia"
    VendorName "NVIDIA Corporation"
    Option "Coolbits" "4"
EndSection

```

**Reboot your system** after adding this file.

### Step 2: Sudoers Configuration

To allow the script to run seamlessly in the background as a keybind, you must bypass the password prompt for `nvidia-settings`.

Run `sudo visudo` (or `sudo EDITOR=nano visudo` if your system lacks vi). Scroll to the absolute bottom of the file and add this line, replacing `YOUR_USERNAME` with your actual Linux user:

```text
YOUR_USERNAME ALL=(root) NOPASSWD: /usr/bin/nvidia-settings

```

### Step 3: The Script

Create the script in your Hyprland config directory:

```bash
mkdir -p ~/.config/hypr/scripts
touch ~/.config/hypr/scripts/gpu-fan-toggle.sh

```

Open `gpu-fan-toggle.sh` and paste the following code:

```bash
#!/bin/bash

# 1. Allow the root user to access the Xwayland display socket
xhost +si:localuser:root > /dev/null

# 2. Query the current fan control state
STATE=$(sudo /usr/bin/nvidia-settings -c $DISPLAY -q "[gpu:0]/GPUFanControlState" -t 2>/dev/null | tr -d ' ')

# 3. Toggle logic
if [ "$STATE" == "1" ]; then
    # Revert to Auto mode
    sudo /usr/bin/nvidia-settings -c $DISPLAY -a "[gpu:0]/GPUFanControlState=0"
    notify-send -t 2000 "GPU Fan" "Switched to Auto Control"
else
    # Engage Manual mode and set fan to 100%
    sudo /usr/bin/nvidia-settings -c $DISPLAY \
        -a "[gpu:0]/GPUFanControlState=1" \
        -a "[fan:0]/GPUTargetFanSpeed=100"
    notify-send -t 2000 -u critical "GPU Fan" "MAXIMUM OVERDRIVE (100%)"
fi

```

Make the script executable:

```bash
chmod +x ~/.config/hypr/scripts/gpu-fan-toggle.sh

```

### Step 4: Hyprland Binding (Lua Syntax)

Open your `hyprland.lua` configuration file and map the script to your preferred shortcut. For example, to bind it to `SUPER + SHIFT + F`:

```lua
local mainMod = "SUPER" 

hl.bind(mainMod .. " + SHIFT + F", function()
    hl.exec_cmd("/home/YOUR_USERNAME/.config/hypr/scripts/gpu-fan-toggle.sh")
end)

```

*Note: Make sure to replace `YOUR_USERNAME` in the path with your actual username so the Lua engine handles the path correctly.*

Reload Hyprland, press your keybind, and listen to the fans spin up!
