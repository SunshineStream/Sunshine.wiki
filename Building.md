**Building**
- [Linux](#linux)
- [Windows](#windows)

## Linux

If you do not wish to clutter your PC with development files, yet you want the very latest version...
You can use these [build scripts](scripts/README.md)
They make use of docker to handle building Sunshine automatically.

Otherwise:
- [Ubuntu 20.04](#ubuntu-20.04)
<!-- - [Ubuntu 21.04](#ubuntu-21.04) -->
<!-- - [Ubuntu 21.10](#ubuntu-21.10) -->
<!-- - [Fedora 33](#fedora-33) -->
<!-- - [Fedora 35](#fedora-35) -->

### Ubuntu-20.04
Install the dependencies:

#### Common Dependencies
```
sudo apt install cmake gcc-10 g++-10 libssl-dev libavdevice-dev libboost-thread-dev libboost-filesystem-dev libboost-log-dev libpulse-dev libopus-dev libevdev-dev
```

#### X11 Dependencies
```
sudo apt install libxtst-dev libx11-dev libxrandr-dev libxfixes-dev libxcb1-dev libxcb-shm0-dev libxcb-xfixes0-dev
```

#### KMS Dependencies
This requires additional [setup](README.md#Setup).
```
sudo apt install libdrm-dev libcap-dev
```

#### Wayland Dependencies
This is for wlroots based compositores, such as Sway
```
sudo apt install libwayland-dev
```

#### Cuda + NvFBC Dependencies
❗ This requires proprietary software
⚠️ On Ubuntu 20.04, the cuda compiler will fail since it's version is too old, it's recommended you compile the sources with the [build scripts](scripts/README.md)
```
sudo apt install nvidia-cuda-dev nvidia-cuda-toolkit
```

#### FFMPEG Dependencies
⚠️ Warning:
You might require ffmpeg version >= 4.3. Check the troubleshooting section for more information.

#### Compilation
```bash
git clone https://github.com/loki-47-6F-64/sunshine.git --recurse-submodules
```
```bash
cd sunshine && mkdir build && cd build
```
```bash
cmake -DCMAKE_C_COMPILER=gcc-10 -DCMAKE_CXX_COMPILER=g++-10 ..
```
```bash
make -j ${nproc}
```

#### Setup
ℹ️ sunshine needs access to uinput to create mouse and gamepad events:

- Add user to group 'input':
 `usermod -a -G input $USER`
- Create udev rules:
 - Run the following command: 
 `nano /etc/udev/rules.d/85-sunshine-input.rules`
 - Input the following contents:
 `KERNEL=="uinput", GROUP="input", MODE="0660"`
 - Save the file and exit
  1. `CTRL+X` to start exit
  2. `Y` to save modifications
- `assets/sunshine.conf` is an example configuration file. Modify it as you see fit, then use it by running: 
 `sunshine <path to conf>/sunshine.conf`
- Configure autostart service
 `<build directory>/sunshine.service` is used to start sunshine in the background. To use it, do the following:
 1. Copy it to the users systemd, `cp sunshine.service ~/.config/systemd/user/`
 2. Starting
  - Onetime: 
   `systemctl --user start sunshine`
  - Always on boot:
   `systemctl --user enable sunshine`

- `assets/apps.json` is an [example](README.md#application-list) of a list of applications that are started just before running a stream

#### Additional Setup for KMS:
Please note that `cap_sys_admin` may as well be root, except you don't need to be root to run it.
It's necessary to allow Sunshine to use KMS
- `sudo setcap cap_sys_admin+p sunshine`


#### Troubleshooting
- If you get "Could not create Sunshine Gamepad: Permission Denied", ensure you are part of the group "input":
	- `groups $USER`
	
- If Sunshine sends audio from the microphone instead of the speaker, try the following steps:
	1. Check whether you're using Pulseaudio or Pipewire
		- Pulseaudio: Use `pacmd list-sources | grep "name:"`
		- Pipewire: Use `pactl info | grep Source`. In some causes you'd need to use the `sink` device. Try `pactl info | grep Sink`, if _Source_ doesn't work. If neither work, try `pactl list short sources` and use trial and error on each device.
	2. Copy the name to the configuration option "audio_sink"
	3. Restart sunshine

- If you get "Error: Failed to create client: Daemon not running", ensure that your avahi-daemon is running:
	- `systemctl status avahi-daemon`

- If you use hardware acceleration on Linux using an Intel or an AMD GPU (with VAAPI), you will get tons of [graphical issues](https://github.com/loki-47-6F-64/sunshine/issues/228) if your ffmpeg version is < 4.3. If it is not available in your distribution's repositories, consider using a newer version of your distribution.
	- Ubuntu started to ship ffmpeg 4.3 starting with groovy (20.10). If you're using an older version, you could use [this PPA](https://launchpad.net/%7Esavoury1/+archive/ubuntu/ffmpeg4) instead of upgrading. **Using PPAs is dangerous and may break your system. Use it at your own risk.**

## Windows

### Windows 10
Install the dependencies:

#### Dependencies
* First you need to install [MSYS2](https://www.msys2.org), then startup "MSYS2 MinGW 64-bit" and install the following packages using:
  ```batch
  pacman -S mingw-w64-x86_64-binutils mingw-w64-x86_64-openssl mingw-w64-x86_64-cmake mingw-w64-x86_64-toolchain mingw-w64-x86_64-opus mingw-w64-x86_64-x265 mingw-w64-x86_64-boost git mingw-w64-x86_64-make cmake make gcc
  ```

#### Compilation
```batch
git clone https://github.com/loki-47-6F-64/sunshine.git --recursive
```
```batch
cd sunshine && mkdir build && cd build
```
```batch
cmake -G"Unix Makefiles" ..
```
```batch
mingw32-make
```
