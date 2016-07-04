https://wiki.qt.io/RaspberryPi2EGLFS 참고

## pi3 준비.. 

* pi3 굽기 
 * `sudo dd if=2016-05-27-raspbian-jessie.img of=/dev/sdc bs=4M status=progress`

* pi3 부팅
 * `sudo raspi-config` 

* uncomment the deb-src line. 
 * `sudo vi /etc/apt/sources.list`

* 필요한 패키지 설치
 * <pre>sudo apt-get update
sudo apt-get build-dep qt4-x11
sudo apt-get build-dep libqt5gui5
sudo apt-get install libudev-dev libinput-dev libts-dev libxcb-xinerama0-dev
sudo mkdir /usr/local/qt5pi
sudo chown pi:pi /usr/local/qt5pi
</pre>

## Host 준비 
* toolchain
 * <pre>mkdir ~/raspi
cd ~/raspi
git clone https://github.com/raspberrypi/tools</pre>

* sysroot 준비 
 * <pre>rsync -avz pi@192.168.25.8:/lib sysroot
rsync -avz pi@192.168.25.8:/usr/include sysroot/usr
rsync -avz pi@192.168.25.8:/usr/lib sysroot/usr
rsync -avz pi@192.168.25.8:/opt/vc sysroot/opt</pre>

* symlink 조정
 * <pre>wget https://raw.githubusercontent.com/riscv/riscv-poky/master/scripts/sysroot-relativelinks.py
chmod +x sysroot-relativelinks.py
./sysroot-relativelinks.py sysroot</pre>

## qtbase 5.7 빌드. 
* qtbase 준비 
<pre>git clone git://code.qt.io/qt/qtbase.git -b 5.7
cd qtbase</pre>

* linux-rasp-pi-g++ 로 시도 ! 
 * <pre>./configure -release -opengl es2 -device linux-rasp-pi-g++ \
-device-option CROSS_COMPILE=~/raspi/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian/bin/arm-linux-gnueabihf- \
-sysroot ~/raspi/sysroot -opensource -confirm-license -make libs \
-prefix /usr/local/qt5pi -extprefix ~/raspi/qt5pi -hostprefix ~/raspi/qt5 -v</pre>
  * OK !! but, 32bit

* linux-rpi3-g++로 시도 ! raspberrypi3에 맞는 설정인듯... 
 * Unknown CPU Architecture armv8을 아예 이해할 수 없는 상황인듯... 

* linux-rpi3-g++을 aarch64-linux-gnu- 로 시도.. 
 * <pre>./configure -release -opengl es2 -device linux-rpi3-g++ -c++std 11 \
                      -device-option CROSS_COMPILE=/usr/bin/aarch64-linux-gnu- \
                      -sysroot /ssd/rpi/try2/sysroot -opensource -confirm-license -make libs \
                      -prefix /usr/local/qt5pi -extprefix /ssd/rpi/try2/raspi/qt5pi -hostprefix /ssd/rpi/try2/raspi/qt5 -v </pre>
  * <pre>/usr/bin/aarch64-linux-gnu-g++ -c -march=armv8-a -mtune=cortex-a53 -mfpu=crypto-neon-fp-armv8 -mfloat-abi=hard --sysroot=/ssd/rpi/try2/sysroot --sysroot=/ssd/rpi/try2/sysroot -g -std=gnu++11 -Wall -W -fPIC  -I. -I../../mkspecs/devices/linux-rpi3-g++ -o arch.o arch.cpp
aarch64-linux-gnu-g++: error: unrecognized command line option ‘-mfpu=crypto-neon-fp-armv8’
aarch64-linux-gnu-g++: error: unrecognized command line option ‘-mfloat-abi=hard’
Makefile:538: recipe for target 'arch.o' failed
make: *** [arch.o] Error 1
Unable to determine architecture!</pre>
  * mkspecs/devices/linux-rpi3-g++/qmake.conf 에서 mfpu, hard-float 조정하고 
   * <pre>#QMAKE_CFLAGS            = -march=armv8-a -mtune=cortex-a53 -mfpu=crypto-neon-fp-armv8
QMAKE_CFLAGS            = -march=armv8-a -mtune=cortex-a53 -mfpu=vfp
QMAKE_CXXFLAGS          = $$QMAKE_CFLAGS
#DISTRO_OPTS            += hard-float
#DISTRO_OPTS            += deb-multi-arch</pre>
    * <pre>/usr/bin/aarch64-linux-gnu-g++ -c -march=armv8-a -mtune=cortex-a53 -mfpu=vfp -mfloat-abi=softfp --sysroot=/ssd/rpi/try2/sysroot --sysroot=/ssd/rpi/try2/sysroot -g -std=gnu++11 -Wall -W -fPIC  -I. -I../../mkspecs/devices/linux-rpi3-g++ -o arch.o arch.cpp
aarch64-linux-gnu-g++: error: unrecognized command line option ‘-mfpu=vfp’
aarch64-linux-gnu-g++: error: unrecognized command line option ‘-mfloat-abi=softfp’
Makefile:538: recipe for target 'arch.o' failed
make: *** [arch.o] Error 1
Unable to determine architecture!</pre>

* linux-rasp-pi-g++, aarch64-linux-gnu- 로 시도.. 
 * <pre>./configure -release -opengl es2 -device linux-rasp-pi-g++ -c++std 11 \
                      -device-option CROSS_COMPILE=/usr/bin/aarch64-linux-gnu- \
                      -sysroot /ssd/rpi/try2/sysroot -opensource -confirm-license -make libs \
                      -prefix /usr/local/qt5pi -extprefix /ssd/rpi/try2/raspi/qt5pi -hostprefix /ssd/rpi
  * <pre>aarch64-linux-gnu-g++: error: unrecognized argument in option ‘-mabi=aapcs-linux’
aarch64-linux-gnu-g++: note: valid arguments to ‘-mabi=’ are: ilp32 lp64
aarch64-linux-gnu-g++: error: unrecognized command line option ‘-marm’
aarch64-linux-gnu-g++: error: unrecognized command line option ‘-mfpu=vfp’
aarch64-linux-gnu-g++: error: unrecognized command line option ‘-mfloat-abi=hard’
Makefile:196: recipe for target 'arch.o' failed
make: *** [arch.o] Error 1
Unable to determine architecture!

</pre>
* rpi3를 지원하는 크로스컴파일러는 어디에 ??? 

* make
* make install

# 타겟에 설치 
* rsync -avz qt5pi pi@192.168.25.8:/usr/local
* 샘플 돌려보기~ 
 * <pre>cd qtbase/examples/opengl/qopenglwidget
~/raspi/qt5/bin/qmake
make
scp qopenglwidget pi@IP:/home/pi</pre>

* linker가 qt lib을 찾을 수 있게.. 
<pre>echo /usr/local/qt5pi/lib | sudo tee /etc/ld.so.conf.d/qt5pi.conf
sudo ldconfig</pre>

* fix EGL/GLES lib nonsense 
<pre>sudo rm /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0 /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0
sudo ln -s /opt/vc/lib/libEGL.so /usr/lib/arm-linux-gnueabihf/libEGL.so.1.0.0
sudo ln -s /opt/vc/lib/libGLESv2.so /usr/lib/arm-linux-gnueabihf/libGLESv2.so.2.0.0</pre>

* run 
 * ~/qopenglwidget 

# QT Creator 설정
* device
* compiler 
* debugger
* qt version
* build & run 

# 리모트에서 실행하기 위해 
* *.pro 에... 
* <pre>target.path = /home/pi
INSTALLS += target</pre>