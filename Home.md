### Setup assumptions
- By default, the system and applications run on the AMD dGPU or an integrated GPU to ensure maximum compatibility and stability
- The user can run any application on the NVIDIA GPU using PRIME offloading without reconnecting monitors
- It is possible to run a Windows virtual machine with NVIDIA GPU PCIe passthrough without requiring a system reboot
- VM display is handled via Looking Glass with clipboard, high refresh rate and HDR support
- Minimal performance cost and latency - in testing, I achieved only around 5% lower GPU and CPU performance in the VM compared to bare-metal Windows, and the latency is imperceptible. PRIME offloading does not affect performance at all

### Presentation

https://www.youtube.com/watch?v=KDzlMwB48c4


### Limitations
- Wayland is required, X11 is not supported
- You cannot use the NVIDIA GPU on Linux and in a Windows VM at the same time
- The setup *may*  may require additional steps (I was unable to get it working on GNOME + GDM). With more "low-level" WMs like Hyprland, the chances of success are higher since you have more control.
- Due to limitations of NVIDIA open-source drivers, only Turing (RTX 20xx / GTX 16xx) and newer GPUs are supported in this guide, but older GPUs MAY work with some very fine tuning.
- PRIME offloading does not work with Wayland and it's unfixable for now. Luckily Steam, games and Proton works are created for X11 and works through xwayland so they will work without any problems

This guide is written based on my setup - Arch Linux (KDE + SDDM, Wayland), AMD dGPU (RX 6600) as the primary GPU for Linux and NVIDIA dGPU (RTX 5080) is secondary (for games and Windows VM).

### Known issues
- This setup does not work with GNOME + GDM, it looks VM binds to NVIDIA GPU even with all environment variables. Probably it can be fixed but we didn't find a fix for now
- Seems like NVENC AV1 doesn't work properly in OBS for the moment
- Jellyfin app always binds to NVIDIA GPU, workaround: use Jellyfin in your browser instead of application

### Authors
- [Mikołaj Gałązka](https://github.com/mikigal) - research, testing, scripts, documentation
- [Adam Grzegorzewski](https://github.com/SocketByte) - research, testing, documentation improvements, dvmm tool