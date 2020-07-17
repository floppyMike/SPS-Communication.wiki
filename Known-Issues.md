# g++ version not 8.3.0 or higher
1. Check if your distro is up to date.
```
sudo apt update && sudo apt upgrade
```
2. If the above doesn't work then you should upgrade the distro. In Debian this can be achieved by changing the apt source in `/etc/apt/sources.list.d` to include the Debian Buster release. Then you should run the above again.

# How do I install [libnodave](https://sourceforge.net/projects/libnodave/files/libnodave/libnodave-0.8.5.1/)?
1. Download `libnodave-0.8.5.1` and extract.
2. Read `README.compiling` for the installation procedure for your platform and follow it.

# How do I install the required build tools?
## Windows
The following will require a Visual Studio installation and the C++ Desktop Development package.
1. Go to the Visual Studio Installer and go to `Modify`.
2. Select `C++ CMake tools for Windows` and `Git for Windows`.
3. Click `Modify`.
## Linux
The following will describe the installation on a Debian based OS.
1. Check if the distro is updated.
```
sudo apt update && sudo apt upgrade
```
2. Install `g++`, `cmake` and `git`.
```
sudo apt install g++ cmake git
```