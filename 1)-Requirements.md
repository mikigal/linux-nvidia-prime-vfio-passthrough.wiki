### Requirements
Before starting, you need to have:
- Basic Linux knowledge
- 2 GPUs - an NVIDIA dGPU and any non-NVIDIA dGPU/iGPU (preferably AMD but Intel should be fine too with minor tweaks, we unfortunately don't cover Intel in this guide since we have no way of testing it, please free to contribute your setups).
- A clean Linux installation with a working KDE + SDDM on Wayland, without NVIDIA GPU drivers or additional kernel modules installed.
- Displays that are connected to the AMD dGPU or iGPU
- 32-bit repositories enabled
- Valid IOMMU groups for passthrough (see [IOMMU Groups Verification](https://github.com/mikigal/linux-nvidia-prime-vfio-passthrough/wiki/1\)-Requirements#iommu-groups-verification))

> [!NOTE]
> Keep in mind this guide was tested on and written mainly for **Arch Linux (with additional Fedora support)** and **KDE Plasma 6.7**. It can work on other display environments or distros but it wasn't tested and you will have to use different commands or modify different files for certain steps.

> [!CAUTION]
> For Fedora keep in my to use `sudo dracut --force --regenerate-all` instead of `mkinitcpio -P`

> [!CAUTION]
> IOMMU has to be enabled in your BIOS for this to work. Also it's important that you disable all DMA protections like pre-boot DMA protection or kernel DMA protection. (Those options are generally rare and mostly found on X870 chipsets)

Download all scripts from this repository, make them executable (`chmod +x`) - you will need it later.
 
### BIOS Settings
| Parameter                   | Value      |
|-----------------------------|------------|
| SVM <sup>1</sup>            | Enabled    |
| VT-x <sup>2</sup>           | Enabled    |
| VT-d <sup>2</sup>           | Enabled    |
| IOMMU                       | Enabled    |
| SR-IOV                      | Disabled   |
| DMA Protection <sup>3</sup> | Disabled   |
| Integrated GPU <sup>4</sup> | It depends |

<sup>1</sup> AMD only  
<sup>2</sup> Intel only  
<sup>3</sup> If you don't have this setting, don't worry - it is not present on most motherboards  
<sup>4</sup> If you plan to use two dGPUs (AMD + NVIDIA), disable the iGPU in the BIOS, otherwise leave it enabled

### IOMMU Groups Verification
There are specific requirements for IOMMU groups - no other devices can share a group with NVIDIA (because all devices in the group must be passed through together).

Run the `check-iommu-groups.sh` script and locate any groups containing NVIDIA and AMD GPUs.

Example where you can proceed:
```bash
# All NVIDIA devices are in the same group (in this case group 13)
Group 13:
01:00.0 VGA compatible controller [0300]: NVIDIA Corporation GB203 [GeForce RTX 5080] [10de:2c02] (rev a1)
01:00.1 Audio device [0403]: NVIDIA Corporation GB203 High Definition Audio Controller [10de:22e9] (rev a1)

# AMD GPU is here with ID 12:00.0, in case of AMD GPU it can share group with other devices
Group 21:
0d:00.0 Network controller [0280]: Realtek Semiconductor Co., Ltd. RTL8922AE 802.11be PCIe Wireless Network Adapter [10ec:8922] (rev 01)
0e:00.0 Ethernet controller [0200]: Realtek Semiconductor Co., Ltd. RTL8125 2.5GbE Controller [10ec:8125] (rev 0c)
10:00.0 PCI bridge [0604]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 10 XL Upstream Port of PCI Express Switch [1002:1478] (rev c7)
11:00.0 PCI bridge [0604]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 10 XL Downstream Port of PCI Express Switch [1002:1479]
12:00.0 VGA compatible controller [0300]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 23 [Radeon RX 6600/6600 XT/6600M] [1002:73ff] (rev c7)
12:00.1 Audio device [0403]: Advanced Micro Devices, Inc. [AMD/ATI] Navi 21/23 HDMI/DP Audio Controller [1002:ab28]
13:00.0 USB controller [0c03]: Advanced Micro Devices, Inc. [AMD] 800 Series Chipset USB 3.x XHCI Controller [1022:43fd] (rev 01)
14:00.0 SATA controller [0106]: Advanced Micro Devices, Inc. [AMD] 600 Series Chipset SATA Controller [1022:43f6] (rev 01)]

# There are multiple groups with NVIDIA devices, but each group contains only NVIDIA devices
Group 13:
01:00.0 VGA compatible controller [0300]: NVIDIA Corporation GB203 [GeForce RTX 5080] [10de:2c02] (rev a1)

Group 14:
01:00.1 Audio device [0403]: NVIDIA Corporation GB203 High Definition Audio Controller [10de:22e9] (rev a1)
```

Example where passthrough will NOT work:
```bash
# Other devices are in the same group as NVIDIA
Group 13:
01:00.0 VGA compatible controller [0300]: NVIDIA Corporation GB203 [GeForce RTX 5080] [10de:2c02] (rev a1)
01:00.1 Audio device [0403]: NVIDIA Corporation GB203 High Definition Audio Controller [10de:22e9] (rev a1)
02:00.0 Non-Volatile memory controller [0108]: Samsung Electronics Co Ltd NVMe SSD Controller S4LV008[Pascal] [144d:a80c]
```

If your IOMMU groups look correct, you can continue.  
If not, try moving the NVIDIA GPU to a different PCIe slot. If that doesn't help, workarounds may exist, but they are not covered in this guide. (Look for ACS kernel patch)

Note these values - you will need them later:
- NVIDIA PCIe addresses (in this example: `01:00.0` and `01:00.1`)
- AMD GPU PCIe address (in this example `12:00.0`)
- Vendor and Product IDs (in this example: `10de:2c02` and `10de:22e9`)

### Modifying the scripts
The scripts provided in the repository may need to be modified a little if your PCIe GPU address isn't `01:00.0`.

Open the downloaded scripts (`gpu-check`, `gpu-nvidia-processes`, `gpu-nvidia`, `gpu-prime` and `gpu-vfio`) and look for this line:
```bash
# GPU PCIe address
GPU="01:00.0"
```
Modify that to your actual PCIe address if required and save.