### NVIDIA Autostart
Up to this point, the driver bound to the NVIDIA GPU after boot has been VFIO, so you cannot use PRIME without manually switching the driver first. Let's fix that.

1. Create a systemd service:
```ini
# /etc/systemd/system/nvidia-autostart.service
[Unit]
Description=Switch to NVIDIA after boot
After=user@1000.service
Requires=user@1000.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/bin/gpu-nvidia

[Install]
WantedBy=multi-user.target
```

2. Run:
```bash
sudo systemctl enable nvidia-autostart
```

3. Reboot your system and run:
```bash
gpu-check
```

Expected output:
```bash
❯ gpu-check
Driver in use: nvidia
```