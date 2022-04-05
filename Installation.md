## Linux
### AppImage
1. Download and extract Sunshine-linux.zip

🚧 The AppImage is is experimental at this point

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

---
## MacOS
1. Install [MacPorts](https://www.macports.org)
2. Download the `Portfile` from this repository to `/tmp`
3. In a Terminal run `cd /tmp && sudo port install`
4. Sunshine configuration is in `/opt/local/etc`
5. Run `sunshine` to start the Sunshine server
6. You will be asked to grant access to screen recording and your microphone to be able to stream it

---
## Windows
1. Download and extract Sunshine-Windows.zip
2. Optionally install [ViGEmBus](https://github.com/ViGEm/ViGEmBus/releases)