### Hooks
Hooks allow QEMU to automatically switch drivers between NVIDIA and VFIO when you start and shut down your VM.

1. Stop the VM if it is running, then run the following commands (replace `VM_NAME` with the name of your VM):
```bash
sudo mkdir -p /etc/libvirt/hooks
sudo wget 'https://raw.githubusercontent.com/PassthroughPOST/VFIO-Tools/master/libvirt_hooks/qemu' -O /etc/libvirt/hooks/qemu
sudo chmod +x /etc/libvirt/hooks/qemu
sudo systemctl restart libvirtd
sudo mkdir -p /etc/libvirt/hooks/qemu.d/VM_NAME/{prepare/begin,release/end}
```

2. Create the following files:
```bash
# /etc/libvirt/hooks/qemu.d/VM_NAME/prepare/begin/start.sh
# Executed when the VM starts
# Replace VM_NAME in the path with the name of your VM

#!/bin/bash
/usr/bin/gpu-vfio
```

```bash
# /etc/libvirt/hooks/qemu.d/VM_NAME/release/end/revert.sh
# Executed when the VM stops
# Replace VM_NAME in the path with the name of your VM

#!/bin/bash
/usr/bin/gpu-nvidia
```

3. Run the following commands (replace `VM_NAME` with the name of your VM):
```bash
sudo chmod +x /etc/libvirt/hooks/qemu.d/VM_NAME/prepare/begin/start.sh
sudo chmod +x /etc/libvirt/hooks/qemu.d/VM_NAME/release/end/revert.sh
```

4. Switch the driver to NVIDIA using `gpu-nvidia` (this is the last time you need to do it manually).

5. Start your VM and run `gpu-check`. Expected output:
```bash
❯ sudo gpu-check
Driver in use: vfio-pci
```

6. Stop your VM and run `gpu-check` again. Expected output:
```bash
❯ sudo gpu-check
Driver in use: nvidia
NVIDIA GPU is not used by any process
nvidia-persistenced is working
```