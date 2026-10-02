### Drivers Installation
Install required packages:
```bash
sudo pacman -S mesa vulkan-radeon \
    nvidia-open nvidia-utils nvidia-settings nvidia-prime  \
    lib32-mesa lib32-nvidia-utils \
    libva libva-utils \
    linux-headers dkms \
    xorg-xwayland \
    gamemode
```

> [!WARNING]
> You must use open-source NVIDIA drivers. If you are using a custom kernel (e.g. linux-zen or linux-catchyos), install `nvidia-open-dkms` instead of `nvidia-open`

> [!WARNING]
> If you use Fedora check this guide about installing NVIDIA drivers [https://github.com/roworu/nvidia-fedora-secureboot](https://github.com/roworu/nvidia-fedora-secureboot)


### Configuration
1. Edit the following files (or create them and directories if they don't exist) and add the required values:

```bash
# /etc/sddm.conf.d/10-wayland.conf
# Force SDDM to run on Wayland and prevent it from claiming the NVIDIA GPU

[General]
DisplayServer=wayland
GreeterEnvironment=QT_WAYLAND_SHELL_INTEGRATION=layer-shell

[Wayland]
CompositorCommand=kwin_wayland --drm --no-lockscreen --no-global-shortcuts
```

```bash
# /etc/environment.d/envvars.conf
# Use AMD as the default GPU

__EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/50_mesa.json
VK_LOADER_DRIVERS_SELECT=*radeon*
LIBVA_DRIVER_NAME=radeonsi
__GLX_VENDOR_LIBRARY_NAME=mesa

GAMEMODERUNEXEC="env __NV_PRIME_RENDER_OFFLOAD=1 __VK_LAYER_NV_optimus=NVIDIA_only __GLX_VENDOR_LIBRARY_NAME=nvidia LIBVA_DRIVER_NAME=nvidia __EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/10_nvidia.json VK_LOADER_DRIVERS_SELECT=*nvidia* PROTON_NVIDIA_LIBS=1 PROTON_DLSS_UPGRADE=1"

# These two variables are especially for KDE Plasma 6.7 or newer, if you use other WM don't use them
# Replace XX:XX.X with PCIe address of AMD GPU noted from check-iommu-groups.sh scripts
# IMPORTANT: KWIN_DRM_DEVICES MUST have \ before :, it's not typo
# IMPORTANT: These variables must be wrapped in "" 
KWIN_DRM_DEVICES="/dev/dri/by-path/pci-0000\:XX\:XX.X-card"
KWIN_RENDER_NODES="/dev/dri/by-path/pci-0000:XX:XX.X-render"
```

3. Run `sudo mkinitcpio -P` and reboot your system.

### PRIME Testing
After rebooting, install Steam (the easiest way to test PRIME).

1. Run Steam using `gpu-prime steam`
2. Once launched, check `nvidia-smi` - you should see the Steam process.
3. Install any game (native or well-supported via Proton) and add the following launch options in game settings (gamemode will automatically add required environment variables set it /etc/environment.d/envvars.conf): 
```
gamemoderun %command%
```
4. Verify again using `nvidia-smi` and in-game performance if the NVIDIA GPU is being used. If everything works at this stage and you see Steam and game in `nvidia-smi`, you can continue.
