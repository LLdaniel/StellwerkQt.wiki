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
Last test with Qt5.12 on Raspberry Pi 3B+ and PiOS Bullseye. Adapted from https://wiki.qt.io/RaspberryPi2EGLFS.
## 1. [on RPi] Target dir
Preparing target directory
```
sudo mkdir /usr/local/qt5pi
chown pi:pi /usr/local/qt5pi
```
## 2. [on host] Working dir
Create a working directory and get compilers
```
mkdir ~/raspi
cd ~/raspi
# git clone https://github.com/raspberrypi/tools host
# is deprecated and delivers gcc4.8.x which is not c++11 compatible
sudo apt install gcc-arm-linux-gnueabihf g++-arm-linux-gnueabihf
``` 
## 3. [on host] Sysroot
Create a sysroot.
```
mkdir sysroot sysroot/usr sysroot/opt
rsync -avzh pi@<myPi>:/lib sysroot
rsync -avzh pi@<myPi>:/usr/include sysroot/usr
rsync -avzh pi@<myPi>:/usr/lib sysroot/usr
rsync -avzh pi@<myPi>:/opt/vc sysroot/opt
```
## 4. [on host] Symlinks
Make symlinks relative. 
```
wget https://raw.githubusercontent.com/Kukkimonsuta/rpi-buildqt/master/scripts/utils/sysroot-relativelinks.py
chmod u+x sysroot-relativelinks.py
./sysroot-relativelinks.py # maybe install python-is-python3 package from apt
```
## 5. [on host] Qt config options
Getting _qtbase_ and configuring _Qt_. Here are the compilers needed from step 2. 
The `device-option` for the configure command is:
```
-device-option CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf-
```
Also use the option `-no-use-gold-linker`. 
The Raspberry Pi version for `device` option can be
- _linux-rasp-pi-g++_ for RPi
- _linux-rasp-pi2-g++_ for RPi2
- _linux-rasp-pi3-g++_ for RPi3

## 6. [on host] Build Qt
Configure and build _Qt_ with
```
git clone git://code.qt.io/qt/qtbase.git -b <qt-branch-version>
# for more than qtbase
# git clone git://code.qt.io/qt/qt5.git -b <qt-branch-version>

# currently not needed 
# ./init-repository

./configure -release -opengl es2 -device linux-rasp-pi-g++ -device-option CROSS_COMPILE=/usr/bin/arm-linux-gnueabihf- -sysroot /home/daniel/raspi/sysroot -opensource -confirm-license -make libs -prefix /usr/local/qt5pi -extprefix /home/daniel/raspi/qt5pi -hostprefix /home/daniel/raspi/qt5 -v -no-use-gold-linker -nomake examples -nomake tests -skip qtwebkit -skip qtwebkit-examples

make -j<n>
make install
```
When failed, clean git repo with `git clean -dfx`.
## 7. [on host] Deploying Qt
Deploying _Qt_ to Raspberry Pi.
```
rsync -avzh qt5pi pi@<myPi>:/usr/local
```
## 8. [on host] Test example
Build an example to test if everything is ok. 
```
cd qtbase/examples/opengl/qopenglwidget
~/raspi/qt5/bin/qmake
make -j<n>
scp qopenqlwidget pi@<myPi>:/home/pi
```
## 9. [on RPi] Update RPi libs
Update Raspberry Pi and let linker detect _Qt_ libs
```
echo /usr/local/qt5pi/lib | sudo tee /etc/ld.so.conf.d/qt5pi.conf
sudo ldconfig
```
When facing issues one can also run `00-qt5pi.conf` instead. 
## 10. [on RPi] Fix EGL/GLES libs
When the device uses the mesa version of libEGL libraries _Qt_ apps will also use them. Therefore changing the links after backing the mesa libs up.
```
cd ~/
sudo mv /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0_backup
sudo mv /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0 /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0_backup
sudo ln -s /opt/vc/lib/libEGL.so /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0
sudo ln -s /opt/vc/lib/libGLESv2.so /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0
sudo ln -s /opt/vc/lib/libbrcmEGL.so /opt/vc/lib/libEGL.so
sudo ln -s /opt/vc/lib/libbrcmGLESv2.so /opt/vc/lib/libGLESv2.so
```
Adding additional symbolic links:
```
sudo ln -s /opt/vc/lib/libEGL.so /opt/vc/lib/libEGL.so.1
sudo ln -s /opt/vc/lib/libGLESv2.so /opt/vc/lib/libGLESv2.so.2
```
After these changes the example app should now run with 60fps at fullscreen with mouse and keyboard support. 

## 11. [on host] More _Qt_ modules
Adding more _Qt_ modules works similar to the installation of _qtbase_
```
git clone git://code.qt.io/qt/<qt-module>.git -b <qt-version>
cd <qt-module>

~/raspi/qt5/bin/qmake
make
make install
```
Deploying the changes to raspberry pi
```
rsync -avz qt5pi pi@raspberrypi.local:/usr/local
```
## 12. [on RPi] OpenGL parameter
Adding this to `~/.bashrc`
```
export QT_QPA_EGLFS-PHYSICAL_WIDTH=<width> #in [mm]
export QT_QPA_EGLFS-PHYSICAL_HEIGHT=<height> #in [mm]
export QT_QPA_FONT_DIR=/usr/share/fonts/truetype/dejavu
```
