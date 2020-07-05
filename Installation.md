# v1.0 and onwards
## Installing the binaries directly
### Linux
It is required to compile the binaries. Follow this [section](https://github.com/floppyMike/SPS-Communication/wiki/Installation#Compiling-the-sources) for a step by step guide.
### Win32
Download and extract the files from [here](https://github.com/floppyMike/SPS-Communication/releases) to your desired location and run the executable from the command line.
## Compiling the sources
### Linux
Make sure you have a C++ compiler that can compile C++17 code, cmake and git installed.
1. Download the latest [libnodave repo](https://sourceforge.net/projects/libnodave/) and install it.
2. Clone the latest repo or download a [released repo](https://github.com/floppyMike/SPS-Communication/releases).
```
git clone https://github.com/floppyMike/SPS-Communication.git
```
3. Create a build directory inside the repo.
```
cd SPS-Communication && mkdir build && cd build
```
4. Generate the build files and build it.
```
cmake .. && make
```
5. If everything is done correctly it should result in a valid binary in the `src` directory. If not then please search the [Know Issues](https://github.com/floppyMike/SPS-Communication/wiki/Known-Issues) section for your issue and if you were unsuccessful in finding it then please feel free to ask [here](https://github.com/floppyMike/SPS-Communication/issues).
### Windows
Cmake will generate a visual studio solution here so make sure you have visual studio installed. It isn't necessary to download libnodave because the libraries required are already included.
1. Clone the latest repo or download a [released repo](https://github.com/floppyMike/SPS-Communication/releases).
```
git clone https://github.com/floppyMike/SPS-Communication.git
```
2. Create a build directory inside the repo.
3. Generate the build files and build it.
```
cmake -A Win32 ..
```
4. Open the generated solution inside the build file using visual studio.
5. Be sure to include the `libnodave.dll` file which is located in `win32` into the generated project directory.

# v0.2
## Installing the binaries directly
### Linux
It is required to compile the binaries. Follow this [section](https://github.com/floppyMike/SPS-Communication/wiki/Installation#Compiling-the-sources) for a step by step guide.
### Win32
Download and extract the files from [here](https://github.com/floppyMike/SPS-Communication/releases) to your desired location and run the executable from the command line.
## Compiling the sources
### Linux
Make sure you have gcc version 8.3.0 or above, cmake and git installed.
1. Download the latest [libnodave repo](https://sourceforge.net/projects/libnodave/) and install it.
2. Clone the latest repo or download a [released repo](https://github.com/floppyMike/SPS-Communication/releases).
```
git clone https://github.com/floppyMike/SPS-Communication.git
```
3. Create a build directory inside the repo.
```
cd SPS-Communication && mkdir build && cd build
```
4. Generate the build files and build it.
```
cmake .. && make
```
5. If everything is done correctly it should result in a valid binary. If not then please search the [Know Issues](https://github.com/floppyMike/SPS-Communication/wiki/Known-Issues) section for your issue and if you were unsuccessful in finding it then please feel free to ask [here](https://github.com/floppyMike/SPS-Communication/issues).
### Windows
Cmake will generate a visual studio solution here so make sure you have visual studio installed.
1. Clone the latest repo or download a [released repo](https://github.com/floppyMike/SPS-Communication/releases).
```
git clone https://github.com/floppyMike/SPS-Communication.git
```
2. Create a build directory inside the repo.
3. Generate the build files and build it.
```
cmake -A Win32 ..
```
4. Open the generated solution inside the build file using visual studio.

# v0.1
## Installing the binaries directly
### Linux ARM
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
### Windows x86
1. Download the desired binaries from [here](https://github.com/floppyMike/SPS-Communication/releases).
2. Unzip the zip file.
3. Done

## Building the binaries
### Linux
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