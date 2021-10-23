
Raspberry pi set-up as raspberrypi on the network with packages installed such that cmake will configure without error.

Next we set-up a Linux VM to act as the cross compile host

Ubuntu 21.04
============
```
sudo apt-get install git cmake libglib2.0-dev
sudo apt-get install g++-8-arm-linux-gnueabihf g++-8-multilib-arm-linux-gnueabihf

mkdir ~/piroot
mkdir ~/piroot/usr
mkdir ~/piroot/usr/bin

rsync -rltu pi@raspberrypi:/usr/lib ~/piroot/usr
rsync -rltu pi@raspberrypi:/usr/include ~/piroot/include
rsync -rltu pi@raspberrypi:/opt ~/piroot
```
We need the wx-config binary and as this is a link to /etc/alternatives we want to resolve the link too.

    rsync -rLtu pi@raspberrypi:/usr/bin/wx-config ~/piroot/usr/bin/wx-config

we also need the libs at /lib so do:

    cd ~/piroot
    ln -s usr/lib lib

We then need to fix up some dangling links
    cd ~/piroot/usr/lib/arm-linux-gnueabihf

    rm libpthread.so
    ln -s libpthread.so.0 libpthread.so

    rm libm.so
    ln -s libm.so.6 libm.so

    rm libz.so
    ln -s libz.so.1 libz.so

somewhat oddly, libstdc++.so does not exist so we need that too:

    ln -s libstdc++.so.6 libstdc++.so

 ```
 mkdir ~/dev
 cd dev
 git clone git@github.com:bigianb/pcsx2.git
 cd pcsx2
 git checkout MacOS
 git submodule update --init --recursive
 ```

 Toolchain
 =========
 
create toolchain file in ~/dev called rpi_toolchain.txt with this content


```
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR arm)

set(CMAKE_SYSROOT /home/<username>/piroot)
set(CMAKE_STAGING_PREFIX /home/<username>/stage)
set(CMAKE_LIBRARY_ARCHITECTURE arm-linux-gnueabihf)
set(wxWidgets_CONFIG_OPTIONS --prefix=/home/<username>/piroot/usr)

set(CMAKE_C_COMPILER arm-linux-gnueabihf-gcc-8)
set(CMAKE_CXX_COMPILER arm-linux-gnueabihf-g++-8)

set(CMAKE_C_FLAGS_INIT "-march=armv7+fp -mfpu=neon")
set(CMAKE_EXE_LINKER_FLAGS_INIT "-march=armv7+fp -mfpu=neon -Wl,-rpath-link=/opt/vc/lib")

set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY) 
```

Configure
=========

```
cd ~/dev
mkdir pcsx2_rpi_build
cd pcsx2_rpi_build
cmake -DCMAKE_TOOLCHAIN_FILE=../rpi_toolchain.txt ../pcsx2
```

If you´re having problems then --debug-find is a useful cmake option
