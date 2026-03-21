### Creating a Windows VM
1. Open virt-manager and go to **Edit -> Preferences**, then enable `Enable XML editing`.

2. Download a Windows 11 ISO (Windows 10 was not tested, but it should also work), then create a VM in virt-manager. Set a name without spaces — this will matter later. Do not start the VM after creating it.

3. Go to Overview and verify if `Chipset` is set to `Q35` and `Firmware` is set to `UEFI`

4. Remove the `USB Redirector 1`, `USB Redirector 2`, and `Tablet` devices, then save the settings.

5. Download the latest VirtIO drivers ISO from here: https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/?C=M;O=D and attach it to the VM as a CD image.

6. Go to the settings of the created VM and open the XML editor. The code starts with `<domain type="kvm">` — add `xmlns:qemu="http://libvirt.org/schemas/domain/qemu/1.0"` before `type`.

> [!WARNING]
> Save the XML changes only after completing all modifications. Saving earlier may cause some of the changes to be removed.

7. Make sure the mode parameter in the `cpu` section is set to `host-passthrough`.
8. Add to `cpu` section:
```xml
<feature policy="require" name="topoext"/>
```

7. Modify the `clock` section so it looks like this:
```xml
<clock offset="localtime">
  <timer name="hpet" present="yes"/>
  <timer name="hypervclock" present="yes"/>
</clock>
```

8. Modify **Devices -> Disk** so it looks like this (remember to set your own path to the VM disk):
```xml
<disk type="file" device="disk">
  <driver name="qemu" type="qcow2" cache="none" io="native" discard="unmap"/>
  <source file="/path/to/disk.qcow2"/>
  <target dev="vda" bus="virtio"/>
</disk>
```

9. In the **Devices** section, add:
```xml
<input type='mouse' bus='virtio'/>
<input type='keyboard' bus='virtio'/>
```
> [!TIP]
> It's expected you won't be able to remove PS/2 mouse and keyboard devices. Leave them as they are.

10. Modify the `memballoon` section so it looks like this (after saving, make sure the amount of RAM assigned to the VM has not changed — if it has, correct it):
```xml
<memballoon model="none"/>
```

11. In the **Domain** section, add:
```xml
<qemu:commandline>
  <qemu:arg value="-device"/>
  <qemu:arg value="{'driver':'ivshmem-plain','id':'shmem0','memdev':'looking-glass'}"/>
  <qemu:arg value="-object"/>
  <qemu:arg value="{'qom-type':'memory-backend-file','id':'looking-glass','mem-path':'/dev/kvmfr0','size':SIZE_HERE,'share':true}"/>
</qemu:commandline>
```

Replace `SIZE_HERE` with the selected KVMFR memory size * 1024 * 1024.  
For example, for 32 MB: `SIZE_HERE = 32 * 1024 * 1024 = 33554432`

12. Add your dedicated (passthrough) GPU to the VM using Add Hardware -> PCI. Keep in mind to add all IOMMU group devices (for example a GPU Audio Driver).

> [!WARNING]
> If you notice your GPU doesn't handle passthrough well (you see weird bugs, the VM not working at all or you have an nvidia reset bug) it's recommended that you dump and modify your GPU ROM (vBIOS) and include it to your GPU device XML settings. It won't be covered in this tutorial, but we recommend this one: [GPU ROM dumping tutorial by risingprismtv](https://gitlab.com/risingprismtv/single-gpu-passthrough/-/wikis/6\)-Preparation-and-placing-of-the-ROM-file). Keep in mind this might NOT be necessary for your GPU, and it often isn't for Blackwell GPUs (RTX 5000). Older or mobile Nvidia GPUs might also need some extra steps covered [here](https://gitlab.com/risingprismtv/single-gpu-passthrough/-/wikis/8b\)-\(Optional\)-Older-NVidia-GPUs-extra-step-and-mobile-cards).

13. Switch to VFIO driver using `sudo gpu-vfio`

13. Save the changes, start the VM and install Windows.

14. While selecting drive to install Windows you will notice there's no avaiable drive. You need to install VirtIO controller driver - follow the instructions
![Missing drive](https://github.com/mikigal/linux-nvidia-prime-vfio-passthrough/blob/main/images/disk-virtio-1.png)
![Pick VirtIO driver files](https://github.com/mikigal/linux-nvidia-prime-vfio-passthrough/blob/main/images/disk-virtio-2.png)
![Install driver](https://github.com/mikigal/linux-nvidia-prime-vfio-passthrough/blob/main/images/disk-virtio-3.png)

After installing driver disk will appear. Remember to pick correct version for your OS (Windows 11 or 10)


### Windows Guest Setup

1. Install necessary tools:
- Install [Looking Glass Host](https://looking-glass.io/downloads)
  - Verify if the host service is set to "Automatic" auto-start (Run -> services.msc)
- Install VirtIO drivers from mounted ISO (run virtio-win-guest-tools.exe)
- Install [SPICE Guest Tools](https://www.spice-space.org/download/windows/spice-guest-tools/spice-guest-tools-latest.exe)
- Install your GPU drivers (and MSI Afterburner if you want to overclock your GPU).
- Install and configure [Virtual Display Driver](https://github.com/VirtualDrivers/Virtual-Display-Driver/releases) using VDD control app.
2. Disable sleep and monitor sleep in Windows
3. Shutdown the VM for now.
4. Set Video hardware from "QXL/VGA" to "None" in the VM settings (you don't need it anymore)
5. Start VM again, you will not get video output in virt-manager now, it's intended.
6. Install Looking Glass client
```bash
yay -S looking-glass
```
7. Run `looking-glass-client` and verify if it works.
8. Set resolution and refresh rate in Windows to match your display parameters. If your refresh rate or resolution is not available open VDD Control app, go to Tools -> XML Editor -> Resolution and add your resolution here, apply and press Restart Driver. Go again to Windows settings and set added resolution/refresh rate. Note: Sometimes VDD Control app crashes while exiting XML Editor menu, just close it, and try again
9. Edit looking-glass-client.ini and to enable fullscreen mode by default
```bash
# /etc/looking-glass-client.ini
# Replace WIDTH and HEIGHT with your display resolution

[win]
size=WIDTHxHEIGHT
fullScreen=yes
```

### Bluetooth
Passing single Bluetooth device into VM is not possible. If you plan to use Bluetooth device inside VM you have to pass whole Bluetooth host (while VM is working Bluetooth won't be accesible in host). Go to VM settings -> Add Hardware -> USB Host Device and pick your Bluetooth device. 

If you need Bluetooth on VM and host at the same time best way is to buy some cheap USB Bluetooth dongle and pass it to VM, while keep your built-in Bluetooth at host