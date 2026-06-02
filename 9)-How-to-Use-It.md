### Linux games and applications

After completing the installation, a few additional tweaks are needed for a smoother workflow.

1. For every Steam game you want to run on Linux using the NVIDIA GPU, add the following launch parameters (you can also include any additional Proton parameters if needed):
```bash
gamemoderun %command%
```

2. For desktop applications that you want to run on the NVIDIA GPU, open the KDE Menu Editor and prepend the executable with `gpu-prime`, for example: `gpu-prime /usr/bin/steam`
![KDE Editor](https://github.com/mikigal/linux-nvidia-prime-vfio-passthrough/blob/main/images/kde-editor.png)

From that point on, you can launch those applications from the GUI using the NVIDIA GPU. For other window managers or desktop environments, refer to their documentation on editing application launchers.

> [!TIP]
> If you launch games not from Steam but from app icons directly, you also have to add `gpu-prime` to that particular game!

- **Important:** Steam itself (the launcher) must also be started with `gpu-prime`

### Windows VM
You can configure Looking Glass to start in fullscreen mode and select key for locking mouse cursor inside VM

```bash
# /etc/looking-glass-client.ini
# Replace DISPLAY_WIDTH and DISPLAY_HEIGHT with your display's resolution
# Replace SELECTED_KEY with key name, you can get names by running looking-glass-client -m help

[win]
size=DISPLAY_WIDTHxDISPLAY_HEIGHT
fullScreen=yes

[input]
escapeKey=SELECTED_KEY
```

> [!TIP]
> You can launch the Windows VM with a single click from the taskbar. Check the part of the guide related to [DVMM tool](https://github.com/mikigal/linux-nvidia-prime-vfio-passthrough/wiki/Optional-enhancement:-DVMM)

Most games require locking the mouse cursor inside the VM, otherwise the cursor may move outside the VM window if you have multiple displays. You have to press the selected key while inside the VM to lock/unlock the cursor. To release the cursor, press the key again.
