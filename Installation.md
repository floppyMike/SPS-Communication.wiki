# Installing the binaries directly
## Linux ARM
Make sure your system is updated and you have these packages installed:
```
sudo apt install unzip g++
```
Because this project is programmed using modern c++ it requires g++ to have a version of 8.3.0 or higher. If the requirement is not fulfilled please read the [Known Issues](https://github.com/floppyMike/SPS-Communication/wiki/Known-Issues) section.
1. Download the desired binaries from [here](https://github.com/floppyMike/SPS-Communication/releases).
2. Unzip the zip file.
```
unzip linux_ARM.zip
```
3. Place the shared object file into the /usr/local/lib directory.
```
sudo mv linux_ARM/libnodave.so /usr/local/lib
```
4. Done
## Windows x86
1. Download the desired binaries from [here](https://github.com/floppyMike/SPS-Communication/releases).
2. Unzip the zip file.
3. Done

# Building the binaries
## Linux
1. Clone this project.
```
git clone --recursive https://github.com/floppyMike/SPS-Communication.git
```
2. Compile and install the libnodave binaries.
```
sudo cd SPS-Communication/libnodave && make && make install
```
3. Compile the project.
```
sudo cd ../linux_ARM && make
```
4. Done.