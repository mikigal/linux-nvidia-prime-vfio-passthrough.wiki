### KVMFR
KVMFR is a kernel module used by Looking Glass to minimize latency between the VM and the display window.

First, you need to determine how much memory KVMFR requires - it depends on resolution and dynamic range.

| Resolution | SDR  | HDR  |
|------------|------|------|
| 1920x1080  | 32M  | 64M  |
| 1920x1200  | 32M  | 64M  |
| 2560x1440  | 64M  | 128M |
| 3840x2160  | 128M | 256M |

Choose the correct memory size for your setup and save it - it will be required later.

For other resolutions, check the [Looking Glass documentation](https://looking-glass.io/docs/B6/install/#determining-memory).

1. Clone the Looking Glass repository from GitHub using: `git clone https://github.com/gnif/LookingGlass`
2. Go to the `LookingGlass/module` directory
3. Run:`sudo dkms install .`
4. Create the following files:

```bash
# /etc/udev/rules.d/99-kvmfr.rules
# Apply permissions for the KVMFR device

SUBSYSTEM=="kvmfr", OWNER="libvirt-qemu", GROUP="kvm", MODE="0666"
```

```bash
# /etc/modules-load.d/kvmfr.conf
# Load the KVMFR module at boot

kvmfr
```

```bash
# /etc/modprobe.d/kvmfr.conf
# Set how much memory KVMFR will use (replace SIZE with your chosen value)

options kvmfr static_size_mb=SIZE
```
> [!NOTE]
> This size is specified in megabytes, so if you choose "64M" just enter 64.

5. Edit the QEMU configuration - uncomment `cgroup_device_acl` and add `"/dev/kvmfr0"`. After modification, this section should look like:

```bash
# /etc/libvirt/qemu.conf
# Allow QEMU to use the KVMFR device

cgroup_device_acl = [
    "/dev/null", "/dev/full", "/dev/zero",
    "/dev/random", "/dev/urandom",
    "/dev/ptmx", "/dev/userfaultfd",
    "/dev/kvmfr0"
]
```

Run `sudo mkinitcpio -P` and reboot your system.

After reboot, verify that everything works:

1. Run: `sudo dmesg | grep kvmfr` \
Expected output (you may also see `kvmfr: module verification failed` in logs - it is safe to ignore):
```bash
kvmfr: creating 1 static devices
```

2. Run: `ls -la /dev/kvmfr*` \
Expected output:
```bash
crw-rw-rw- 1 libvirt-qemu kvm 236, 0 03-17 19:55 /dev/kvmfr0
```

If the logs are correct, you can continue. If not, verify that all files were created correctly.

**Without a working KVMFR module, you will not get any video output from the VM.**
