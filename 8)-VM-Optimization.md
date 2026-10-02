### VM Optimization
Do not skip this section - with all optimizations applied, this VM is reaaaaaally quick. Measured about ~5% difference compared to a bare-metal Windows installation which is quite honestly really impressive. 

1. Open the XML editor for your VM.

2. Run `lscpu -e`. Example output:
```bash
❯ lscpu -e
CPU NODE SOCKET CORE L1d:L1i:L2:L3 ONLINE    MAXMHZ   MINMHZ       MHZ
  0    0      0    0 0:0:0:0          yes 5455.9448 624.4760 2350.1750
  1    0      0    1 1:1:1:0          yes 5455.9448 624.4760  624.4760
  2    0      0    2 2:2:2:0          yes 5455.9448 624.4760 4240.8701
  3    0      0    3 3:3:3:0          yes 5455.9448 624.4760 4240.4961
  4    0      0    4 4:4:4:0          yes 5455.9448 624.4760  624.4760
  5    0      0    5 5:5:5:0          yes 5455.9448 624.4760 4235.0171
  6    0      0    6 6:6:6:0          yes 5455.9448 624.4760 4238.8311
  7    0      0    7 7:7:7:0          yes 5455.9448 624.4760 4239.7231
  8    0      0    0 0:0:0:0          yes 5455.9448 624.4760  624.4760
  9    0      0    1 1:1:1:0          yes 5455.9448 624.4760  624.4760
 10    0      0    2 2:2:2:0          yes 5455.9448 624.4760 4234.7759
 11    0      0    3 3:3:3:0          yes 5455.9448 624.4760 4240.3921
 12    0      0    4 4:4:4:0          yes 5455.9448 624.4760 4237.8008
 13    0      0    5 5:5:5:0          yes 5455.9448 624.4760 4246.5132
 14    0      0    6 6:6:6:0          yes 5455.9448 624.4760 4234.5581
 15    0      0    7 7:7:7:0          yes 5455.9448 624.4760 4240.4390
```

3. Add CPU pinning to your VM. You need to choose thread pairs based on the `CORE` column, for example `2 and 10`, `3 and 11`, etc. You need to choose as many threads as you assigned to the VM. Example XML for the `lscpu -e` output above with 7 cores assigned to the VM (12 threads). In `emulatorpin`, set 2 or 4 threads that you leave for the host:
```xml
<vcpu placement="static">14</vcpu>
<cputune>
  <vcpupin vcpu="0" cpuset="1"/>
  <vcpupin vcpu="1" cpuset="9"/>
  <vcpupin vcpu="2" cpuset="2"/>
  <vcpupin vcpu="3" cpuset="10"/>
  <vcpupin vcpu="4" cpuset="3"/>
  <vcpupin vcpu="5" cpuset="11"/>
  <vcpupin vcpu="6" cpuset="4"/>
  <vcpupin vcpu="7" cpuset="12"/>
  <vcpupin vcpu="8" cpuset="5"/>
  <vcpupin vcpu="9" cpuset="13"/>
  <vcpupin vcpu="10" cpuset="6"/>
  <vcpupin vcpu="11" cpuset="14"/>
  <vcpupin vcpu="12" cpuset="7"/>
  <vcpupin vcpu="13" cpuset="15"/>
  <emulatorpin cpuset="0,8"/>
  <iothreadpin iothread="1" cpuset="0,8"/>
</cputune>
```

4. Add the following to the `domain` section:
```xml
<memoryBacking>
  <hugepages/>
</memoryBacking>
```

5. Add the following lines to the QEMU hooks to enable hugepages on the host:

```bash
# /etc/libvirt/hooks/qemu.d/win11/prepare/begin/start.sh
# Replace A and B with thread numbers left for host based on configuration made in step 3. In this example it should be 0,8. If you left more than 2 threads for host simply add more here

echo MEM > /proc/sys/vm/nr_hugepages
systemctl set-property --runtime user.slice AllowedCPUs=A,B
systemctl set-property --runtime system.slice AllowedCPUs=A,B
systemctl set-property --runtime init.scope AllowedCPUs=A,B
```

```bash
# /etc/libvirt/hooks/qemu.d/win11/release/end/revert.sh
# Replace X with number of you threads - 1, e. g. if you CPU has 16 cores set X to 15

echo 0 > /proc/sys/vm/nr_hugepages
systemctl set-property --runtime user.slice AllowedCPUs=0-X
systemctl set-property --runtime system.slice AllowedCPUs=0-X
systemctl set-property --runtime init.scope AllowedCPUs=0-X
```

Replace `MEM` with half of the RAM assigned to the VM, rounded up to the nearest 500.  
Example: `MEM = 24576 / 2 = 12288`, rounded up to `12500` for a VM with `24576 MB` of RAM.

> [!WARNING]
> The selected amount of RAM will be instantly reserved by hugepages when you start a VM. Make sure this amount of RAM is always available, otherwise the VM will not start.

6. Reboot your system and verify that the VM works correctly.
