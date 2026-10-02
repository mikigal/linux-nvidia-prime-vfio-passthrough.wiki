### Setup assumptions
- By default, the system and applications run on the AMD dGPU or an integrated GPU to ensure maximum compatibility and stability
- This guide assumes using KDE Plasma 6.7 or newer. It may or may not work with other DE's.
- The user can run any application on the NVIDIA GPU using PRIME offloading without reconnecting monitors
- It is possible to run a Windows virtual machine with NVIDIA GPU PCIe passthrough without requiring a system reboot
- VM display is handled via Looking Glass with clipboard, high refresh rate and HDR support
- Minimal performance cost and latency - in testing, I achieved only around 10% lower performance in games (mainly in games based on Unreal Engine 5 due to high CPU usage) in the VM compared to bare-metal Windows, and the latency is imperceptible. PRIME offloading does not affect performance at all

### Presentation

https://www.youtube.com/watch?v=KDzlMwB48c4


### Limitations
- **The giant elephant in the room**: No, most anti-cheats will not work here, especially Riot's ~rootkit~ Vanguard. If you care about multiplayer games that don't run natively on Linux, then ~stop caring~ this guide will not be for you. 
- Wayland is required, X11 is not supported
- You cannot use the NVIDIA GPU on Linux and in a Windows VM at the same time
- Due to limitations of NVIDIA open-source drivers, only Turing (RTX 20xx / GTX 16xx) and newer GPUs are supported in this guide, but older GPUs MAY work with some very fine tuning.

This guide is written based on my setup - Arch Linux (but it was also confirmed to work flawless with Fedora), AMD dGPU (RX 6600) as the primary GPU for Linux and NVIDIA dGPU (RTX 5080) is secondary (for games and Windows VM). As long as you have an AMD dGPU/iGPU and Nvidia dGPU you can safely follow this guide without changing anything.

### Known issues
- We couldn't make GNOME + GDM work with this setup, probably because of some environment variables that we're unaware of. This is something we could improve in the future in this guide. Possible workaround: [#2](https://github.com/mikigal/linux-nvidia-prime-vfio-passthrough/issues/2)
- NVENC AV1 doesn't work properly in OBS for the moment
- Jellyfin app always binds to NVIDIA GPU, workaround: use Jellyfin in your browser instead of application
- Gamescope currently does not work with PRIME offloading. Possible workaround: [#1](https://github.com/mikigal/linux-nvidia-prime-vfio-passthrough/issues/1)

### Authors
- [Mikołaj Gałązka](https://github.com/mikigal) - research, testing, scripts, guide
- [Adam Grzegorzewski](https://github.com/SocketByte) - research, testing, guide improvements, dvmm tool