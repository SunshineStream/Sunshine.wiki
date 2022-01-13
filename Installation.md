### Windows
1. Download and extract Sunshine-Windows.zip
2. Optionally install [ViGEmBus](https://github.com/ViGEm/ViGEmBus/releases)

---
### Linux
1. Download and extract Sunshine-linux.zip

🚧 The AppImage is is experimental at this point

---
### Debian Packages
* Ubuntu 20.04
  1. Download sunshine-2004.deb
  2. `sudo apt-get install -f ~/Downloads/sunshine-2004.deb`
* Ubuntu 21.04
  1. Download sunshine-2104.deb
  2. `sudo apt-get install -f ~/Downloads/sunshine-2104.deb`
* Ubuntu 21.10
  1. Download sunshine-2110.deb
  2. `sudo apt-get install -f ~/Downloads/sunshine-2110.deb`
* Debian Buster
  1. Download sunshine-debian.deb
  2. `sudo apt-get install -f ~/Downloads/sunshine-debian.deb`

ℹ️ If this is the first insall
  1. `sudo usermod -a -G input $USER`
  2. Reboot

ℹ️ Optional -- Run Sunshine in the background
  1. `systemctl --user start sunshine`
