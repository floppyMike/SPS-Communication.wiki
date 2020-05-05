# g++ version not 8.3.0 or higher
1. Check if your distro is up to date.
```
sudo apt update && sudo apt upgrade
```
2. If the above doesn't work then you should upgrade the distro. In Debian this can be achieved by changing the apt source in `/etc/apt/sources.list.d` to include the Debian Buster release. Then you should run the above again.