**Building**
- [Linux](#linux)
- [MacOS](#macos)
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
```bash
sudo apt install cmake gcc-10 g++-10 libssl-dev libavdevice-dev libboost-thread-dev libboost-filesystem-dev libboost-log-dev libpulse-dev libopus-dev libevdev-dev
```

#### X11 Dependencies
```bash
sudo apt install libxtst-dev libx11-dev libxrandr-dev libxfixes-dev libxcb1-dev libxcb-shm0-dev libxcb-xfixes0-dev
```

#### KMS Dependencies
This requires additional [setup](README.md#Setup).
```bash
sudo apt install libdrm-dev libcap-dev
```

#### Wayland Dependencies
This is for wlroots based compositores, such as Sway
```bash
sudo apt install libwayland-dev
```

#### Cuda + NvFBC Dependencies
❗ This requires proprietary software
⚠️ On Ubuntu 20.04, the cuda compiler will fail since it's version is too old, it's recommended you compile the sources with the [build scripts](scripts/README.md)
```bash
sudo apt install nvidia-cuda-dev nvidia-cuda-toolkit
```

#### FFMPEG Dependencies
⚠️ Warning:
You might require ffmpeg version >= 4.3. Check the troubleshooting section for more information.

#### Compilation
```bash
git clone https://github.com/SunshineStream/Sunshine.git --recurse-submodules
cd sunshine && mkdir build && cd build
cmake -DCMAKE_C_COMPILER=gcc-10 -DCMAKE_CXX_COMPILER=g++-10 ..
make -j ${nproc}
```

## macOS

### Requirements:
macOS Big Sur and Xcode 12.5+:

Either, using [MacPorts](https://www.macports.org), install the following
```bash
sudo port install cmake boost libopus ffmpeg
```

Or, using [Homebrew](https://brew.sh), install the follwoing:
```bash
brew install boost cmake ffmpeg libopusenc
# if there are issues with an SSL header that is not found:
cd /usr/local/include
ln -s ../opt/openssl/include/openssl .
```

### Compilation:
```bash
git clone https://github.com/SunshineStream/Sunshine.git --recurse-submodules
cd sunshine && mkdir build && cd build
cmake ..
make -j ${nproc}
```

If cmake fails complaining to find Boost, try to set the path explicitly: `cmake -DBOOST_ROOT=[boost path] ..`, e.g.
```bash
cmake -DBOOST_ROOT=/opt/local/libexec/boost/1.76 ..
```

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
git clone https://github.com/SunshineStream/Sunshine.git --recursive
cd sunshine && mkdir build && cd build
cmake -G"Unix Makefiles" ..
mingw32-make
```
