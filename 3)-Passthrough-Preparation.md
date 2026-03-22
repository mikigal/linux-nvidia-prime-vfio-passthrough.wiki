### Passthrough Preparation

1. Add kernel parameters:
```bash
iommu=pt vfio-pci.ids=VID:PID,VID:PID nvidia_drm.modeset=1
```

Replace `VID:PID` with the IDs of your NVIDIA devices gathered earlier. If you have more than one device in your IOMMU group then add additional `VID:PID` entries separated by commas.

Additionally:
- For AMD CPUs: add `amd_iommu=on`
- For Intel CPUs: add `intel_iommu=on`

2. Ensure your NVIDIA Persistence Daemon is disabled globally:
```bash
sudo systemctl disable nvidia-persistenced
```
> [!NOTE]
> NVIDIA Persistence Daemon will be loaded dynamically through `gpu-nvidia` and `gpu-vfio` scripts later.

3. Create the following files:

```bash
# /etc/modprobe.d/gpu-order.conf
# Load AMD GPU kernel module before NVIDIA

softdep nvidia pre: amdgpu
```

```bash
# /etc/modprobe.d/nvidia.conf
# Without modeset=1 PRIME performance is much lower

options nvidia_drm modeset=1
```

```bash
# /etc/modprobe.d/nvidia-blacklist.conf
# Prevent NVIDIA modules from loading at boot

blacklist nvidia
blacklist nvidia_drm
blacklist nvidia_modeset
blacklist nvidia_uvm
```

```bash
# /etc/modprobe.d/vfio.conf
# Mark devices for passthrough
# Replace VID:PID with values from step 3

options vfio-pci ids=VID:PID,VID:PID
```

```bash
# /etc/modules-load.d/vfio.conf
# Load VFIO modules at boot

vfio
vfio_iommu_type1
vfio_pci
vfio_virqfd
```

Run `sudo mkinitcpio -P` and reboot your system.

### Passthrough Tests
Now you need to verify that loading and unloading GPU drivers works correctly.

1. After reboot, the GPU driver should be `vfio-pci` (at least for now). Verify this using the `gpu-check` script.  
Expected output:
```bash
❯ gpu-check 
Driver in use: vfio-pci
```

2. Switch the GPU driver to NVIDIA using the `sudo gpu-nvidia` script.  
Expected output:
```bash
❯ sudo gpu-nvidia
Driver in use: nvidia
Loaded NVIDIA driver successfully
```

3. Verify that PRIME offloading still works as described earlier.  
**Close the game and Steam before continuing. Do not just close Steam, kill it entirely.**

4. Switch the GPU driver back to VFIO using the `sudo gpu-vfio` script.  
Expected output:
```bash
❯ sudo gpu-vfio   
Driver in use: vfio-pci
Loaded vfio-pci driver successfully
```

If you get the expected outputs and PRIME offloading still works, you can continue.

If you see errors like `Module is in use`, it means some process is still using the NVIDIA device and prevents the driver from unloading — verify that all previous steps were completed correctly. 

You can check what is using NVIDIA with `lsof | grep nvidia` and `lsmod | grep nvidia` (note: `lsmod` output can be harder to interpret, so make sure you understand how to read it).

**If you encounter any errors while switching drivers, DO NOT continue - nothing will work properly.**