### DVMM
[DVMM](https://github.com/SocketByte/dvmm) is a simple tray application that allows you to easily track your current GPU state (either VFIO or PRIME) and launch your VM + Looking Glass automatically with just one button click. It also monitors your Looking Glass instance and when closed, automatically shutdowns your VM.

![DVMM Preview](https://github.com/mikigal/linux-nvidia-prime-vfio-passthrough/blob/main/images/dvmm.png)

It uses standard dbus tray protocol ([StatusNotifierItem](https://www.freedesktop.org/wiki/Specifications/StatusNotifierItem/)) so it should work on any DE that implements it. (KDE and GNOME both support it well)

## Setup
1. Install dependencies:
```bash
sudo pacman -S gtk3 libayatana-appindicator cmake
```
2. Build the project using CMake
```bash
git clone https://github.com/SocketByte/dvmm.git
cd dvmm
mkdir -p build
cd build
cmake ..
make
```
3. Create two icons (`vfio.png` and `nvidia.png`) at `~/.config/dvmm`
4. Create the config file `~/.config/dvmm/vm.conf` and write the name of your VM in it.
5. Install the application to `/usr/bin`:
```bash
sudo cp dvmm /usr/bin/dvmm
```
6. Create an autostart script.
### For KDE
```bash
# autostart-dvmm.sh
sleep 3
/usr/bin/dvmm
```
```bash
sudo chmod +x ./autostart-dvmm.sh
```
Add it through the KDE autostart settings GUI as a new autostart as login script.