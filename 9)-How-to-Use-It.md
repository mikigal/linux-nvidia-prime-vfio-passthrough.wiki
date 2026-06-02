### How to Use It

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

3. You can launch Looking Glass from the GUI in fullscreen mode, while resolution-related parameters are configured in its configuration file.