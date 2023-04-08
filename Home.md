# Welcome to the StellwerkQt wiki!

Here you can find further information to the signalling control center for a model train. Part one is about the general idea of the control center and part two about setting routes in the program.

# General information about the signalling control center.
State of the art of german railway control center are so called electronic control center [_ESTW_](https://de.wikipedia.org/wiki/Stellwerk#Elektronisches_Stellwerk_(ESTW)). Modelled after such ESTW this program can control a model train with a RaspberryPi. 
## Hardware
### Inputs 
Necessary inputs are feedback from the track segments and turnouts to see where trains occupy railways.
### Output
As output there are the directions of the turnouts and the different signal displays for main, distant and shunt signals.
### Circuit 
TIP120 are essentially used for the circuit to control the turnouts. To have more pins available the Pi is connected to serial-in/parallel-out shift register.   
## Software
The used language is C++ in combination with Qt for the graphical user interface and the wiringPi library to control the GPIOs of the Pi. 

# Controling the program
The main idea is to permit whole routes on the railway by clicking the start and end signal. All elements including segments, turnouts and road crossings will be automatically set and changed in the needed way.
After the train occupies step by step the different segments and turnouts, the route will be unlocked and the next route can be set. 
## From start signal to end signal
Click the start and subsequently the end signal to install routes. It is possible to set routes between main signals or between shunt signals. It is also possible to set transition routes from shunt to main signals and vice versa. Distant signals show the corresponding main signal screen and are set automatically.
Double clicking deletes already set routes. 
Due to already reserved routes it is possible to remember one route in a memory. As soon as this memorized route can be set without collisions the memory installs this route automatically. When the route memory is active the dark blue squares indicate the direction. 

# Updated instructions for cross compiling Qt for RaspberryPi (armhf)
Last test with Qt5.15 on Raspberry Pi 3B+ and PiOS Bullseye. Host system was Debian Bullseye. 
Adapted from [Qt Wiki Pi2EGLFS](https://wiki.qt.io/RaspberryPi2EGLFS) and [codecepts Blog](http://codecepts.de/en/cross-compiling-qt-5-15-with-qtwebengine-for-raspberry-pi-3/)

## 1. [Pi] Installation prequesites
```
sudo apt update
sudo apt full-upgrade
sudo apt install libfontconfig1-dev libdbus-1-dev libnss3-dev libxkbcommon-dev libjpeg-dev libasound2-dev libudev-dev libgles2-mesa-dev
sudo mkdir /usr/local/qt5pi
sudo chown -R pi:pi /usr/local/qt5pi # qt for arm arch

# get egl libraries with a firmware update, they will be saved in /opt/vc
sudo rpi-update
```
## 2. [Host] Installation prequesites
`sudo apt install g++-multilib python pkg-config gperf bison flex libnss3-dev`

## 3. [Host] Create a directory to manage the cross compilation
```
mkdir ~/raspi
mkdir -p ~/raspi/sysroot
mkdir -p ~/raspi/toolchain
```

## 4. [Host] Get a working toolchain
```
cd ~/raspi/toolchain
wget https://releases.linaro.org/components/toolchain/binaries/7.5-2019.12/arm-linux-gnueabihf/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf.tar.xz
tar xf gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf.tar.xz
rm gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf.tar.xz
```

## 5. [Host] Get script to change absolute links to relative ones (needed later)
```
cd ~/raspi
wget https://raw.githubusercontent.com/riscv/riscv-poky/master/scripts/sysroot-relativelinks.py
chmod +x sysroot-relativelinks.py
```

## 6. [Host] Get Qt5
```
git clone https://github.com/qt/qt5.git
cd qt5
git checkout 5.15
./init-repository --module-subset=qtbase,qtsvg
```

## 7. [Host] Get/Update sysroot
```
cd ~/raspi
rsync -avzR --rsync-path="sudo rsync" pi@<ip>:/lib :/usr/include :/usr/lib :/usr/share/pkgconfig/ :/opt/vc  sysroot
```

## 8. [Host] Configure Qt Essentials in a new directory
```
cd ~/raspi/qt5/qtbase/mkspecs/devices
cp -r linux-rasp-pi3-g++/ linux-rasp-pi3-brcm-g++/
nano linux-rasp-pi3-brcm-g++/qmake.conf
```
```
# qmake configuration for the Raspberry Pi 3 using the Broadcom graphics stack
# MODIFIED to use the library names that are shipped since 2016
#
# Also setting the linker flags according to the pkg-config files that are shipped with the libraries.
# Remove egl.pc and glesv2.pc from /usr/lib/arm-linux-gnueabihf/pkgconfig/ for these to take effect.
# The reason for using static values instead of supplying the correct pkg-config files is that configure ignores -pthread from there
#
# Including headers from /opt/vc first, but also from mesa version of EGL and GLES, since the /opt/vc headers are from 2009 and don't work with qtwebengine.
# This way you can make mesa headers available by manually removing directories EGL, GLES and GLES2 from /opt/vc/include before building.
include(../common/linux_device_pre.conf)
# Let the linker know about /opt/vc/lib. Required for EGL config.test (at least) because brcmGLESv2 also needs brcmEGL.
QMAKE_RPATHLINKDIR_POST += $$[QT_SYSROOT]/opt/vc/lib
VC_LIBRARY_PATH         = $$[QT_SYSROOT]/opt/vc/lib
VC_INCLUDE_PATH         = $$[QT_SYSROOT]/opt/vc/include
MESA_INCLUDE_PATH    = $$[QT_SYSROOT]/usr/include
QMAKE_LIBDIR_OPENGL_ES2 = $${VC_LIBRARY_PATH}
QMAKE_LIBDIR_EGL        = $$QMAKE_LIBDIR_OPENGL_ES2
QMAKE_LIBDIR_OPENVG     = $$QMAKE_LIBDIR_OPENGL_ES2
QMAKE_LIBDIR_BCM_HOST   = $$VC_LIBRARY_PATH
QMAKE_INCDIR_EGL        = \
                        $${VC_INCLUDE_PATH} \
                        $${MESA_INCLUDE_PATH} \
                        $${VC_INCLUDE_PATH}/interface/vcos/pthreads \
                        $${VC_INCLUDE_PATH}/interface/vmcs_host/linux
QMAKE_INCDIR_OPENGL_ES2 = $${QMAKE_INCDIR_EGL}
QMAKE_INCDIR_BCM_HOST   = $$VC_INCLUDE_PATH
# recreating pkg-config --libs glesv2
QMAKE_LIBS_OPENGL_ES2   = -L$${VC_LIBRARY_PATH} -lbrcmGLESv2 -lbcm_host -lvcos -lvchiq_arm -pthread
# recreating pkg-config --libs egl
QMAKE_LIBS_EGL          = -L$${VC_LIBRARY_PATH} -lbrcmEGL -lbrcmGLESv2 -lbcm_host -lvchostif -lbcm_host -lvcos -lvchiq_arm -pthread
#recreating pkg-config --libs bcm_host
QMAKE_LIBS_BCM_HOST     = -L$${VC_LIBRARY_PATH} -lbcm_host -lvcos -lvchiq_arm -pthread
QMAKE_CFLAGS            = -march=armv8-a -mtune=cortex-a53 -mfpu=crypto-neon-fp-armv8
QMAKE_CXXFLAGS          = $$QMAKE_CFLAGS
DISTRO_OPTS            += hard-float
DISTRO_OPTS            += deb-multi-arch
EGLFS_DEVICE_INTEGRATION= eglfs_brcm
include(../common/linux_arm_device_post.conf)
load(qt_config)
```

## 9. [Host] pkg-config
Package and library serach is done by Qt with the use of pkg-config (on the Pi) and where the lib is located. When using the open source mesa libs then do the following:
```
cd ~/raspi/sysroot/usr/lib/arm-linux-gnueabihf/pkgconfig/

mv egl.pc egl.pc.mesa
mv glesv2.pc glesv2.pc.mesa
```

## 10. [Host] Configure Qt
```
cd ~/raspi
mkdir build && cd build
../qt5/configure \
-opengl es2 -device linux-rasp-pi3-brcm-g++ \
-device-option CROSS_COMPILE=/home/daniel/raspi/toolchain/gcc-linaro-7.5.0-2019.12-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- \
-sysroot /home/daniel/raspi/sysroot \
-prefix /usr/local/qt5pi \
-extprefix /home/daniel/raspi/build/targetBinaries \
-hostprefix /home/daniel/raspi/build/hostBinaries \
-opensource -confirm-license \
-release -v \
-nomake examples \
-no-use-gold-linker \
-skip qtwebengine \
2>&1 | tee ../configure$(date +"%s").log

make -j8 2>&1 | tee ../make$(date +"%s").log
make install 2>&1 | tee ../install$(date +"%s").log
```

## 11. [Host] Build sub modules like qtsvg
``` 
cd ~/raspi/build
~/raspi/build/hostBinaries/bin/qmake ~/raspi/qt5/qtsvg 2>&1 | tee ../qmake$(date +"%s").log
make -j8 2>&1 | tee ../make$(date +"%s").log
make install 2>&1 | tee ../install$(date +"%s").log
```

## 12. [Host] Send/Update binaries to Pi
`rsync -avz --rsync-path="sudo rsync" ~/raspi/build/targetBinaries/ pi@<ip>:/usr/local/qt5pi/`

## 13. [Pi] Preparing WiringPi
Build WiringPi on Pi itself and copy the files to the host
```
git clone https://github.com/WiringPi/WiringPi.git
cd WiringPi
./build

scp -r ../WiringPi daniel@<host>:~/Documents/StellwerkQt/
```

## 13. [Host] Building StellwerkQt
```
~/raspi/build/hostBinaries/bin/qmake StellwerkQt.pro
make -j8

scp StellwerkQt pi@<ip>~/
```

## 14. [Pi] OpenGL parameter
Adding this to `~/.bashrc`
```
export QT_QPA_EGLFS-PHYSICAL_WIDTH=<width> #in [mm]
export QT_QPA_EGLFS-PHYSICAL_HEIGHT=<height> #in [mm]
export QT_QPA_FONT_DIR=/usr/share/fonts/truetype/dejavu
```
