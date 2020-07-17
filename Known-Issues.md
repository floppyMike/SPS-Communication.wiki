# The project doesn't compile.
* Check if you installed [libnodave](https://sourceforge.net/projects/libnodave/files/libnodave/libnodave-0.8.5.1/).
* Check if your distro is up to date.
```
sudo apt update && sudo apt upgrade
```
* Check if your compiler is capable of compiling C++17 code.
   * g++
      * The version must be above or equal 7.1 `g++ --version`
   * clang
      * The version must be above 5.0 `clang --version`
   * **If the above doesn't work then you should upgrade the distro. Either by `sudo apt dist-upgrade` or by changing the apt source in `/etc/apt/sources.list.d` to include the Debian Buster release.**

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