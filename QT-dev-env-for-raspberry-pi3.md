reference : http://exploreembedded.tumblr.com/post/115333857238/guide-to-cross-compile-qt-54-for-the-raspberry-pi

# Try
* archlinux => failed 
* ubuntu 14.04.4 => ok 

# Ubuntu 
## download tools 
<pre>
mkdir ~/rpi-tools
cd rpi-tools
git clone https://github.com/raspberrypi/tools.git
cd tools
cd ../
git clone https://gitorious.org/cross-compile-tools/cross-compile-tools.git
sudo apt-get install lib32z1
</pre>

## download raspbian image
<pre>
2016-05-27-raspbian-jessie.img
/s/rpi file 2016-05-27-raspbian-jessie.img  
2016-05-27-raspbian-jessie.img: DOS/MBR boot sector; partition 1 : ID=0xc, start-CHS (0x0,130,3), end-CHS (0x8,138,2), startsector 8192, 129024 sectors; partition 2 : ID=0x83, start-CHS (0x8,138,3), end-CHS (0x1e8,162,58), startsector 137216, 7712768 sectors
</pre>
* offset = 137216*512 = 70254592

## download qt source 
<pre>
cd ~/Downloads
wget http://download.qt.io/archive/qt/5.7/5.7.0/single/qt-everywhere-opensource-src-5.7.0.tar.gz
tar xvzf qt-everywhere-opensource-src-5.7.0.tar.gz
</pre>

## setup rootfs 
### mount rootfs 
<pre>
sudo mkdir /mnt/rasp-pi-rootfs
sudo mount -o loop,offset=70254592 ~/Downloads/2016-05-27-raspbian-jessie.img /mnt/rasp-pi-rootfs/
</pre>

### set lib path
<pre>
cd ~/rpi-tools/cross-compile-tools
./fixQualifiedLibraryPaths /mnt/rasp-pi-rootfs ~/rpi-tools/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf-gcc
</pre>

### set env 
<pre>
export RPI_SYSROOT=/mnt/rasp-pi-rootfs 
export RPI_TOOLCHAIN=~/rpi-tools/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin/arm-linux-gnueabihf- 
</pre>

## build qt source 
<pre>
cd ~/Downloads/qt-everywhere-opensource-src-5.7.0
./configure -opengl es2 -device linux-rasp-pi-g++ -fontconfig -device-option CROSS_COMPILE=$RPI_TOOLCHAIN -sysroot $RPI_SYSROOT -opensource -confirm-license -optimized-qmake -reduce-exports -release -make libs -prefix /usr/local/qt57pi
make -j4
sudo make install 
</pre>

## install 
<pre> 
sync
sudo umount /mnt/rasp-pi-rootfs
sudo dd bs=4M if=2016-05-27-raspbian-jessie.img of=/dev/mmcblk0
sync
</pre>

## boot up raspberry pi

## setup Qt creator 
