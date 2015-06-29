__Horus__ is an Open Source software for 3D scanning. It has been developed by bq, and released to the community under [GPLv2](http://www.gnu.org/licenses/gpl-2.0.html). It is written in Python language.

This application offers a graphical user interface to connect, control, adjust, calibrate and scan object with an open source 3D scanner. Also it contains real-time visualization of 3D point clouds. You can find all the sources on [Horus GitHub](https://github.com/bq/horus).

Firmware uses Gcode commands in order to control motor and lasers. Sources are located on [Horus Firmware GitHub](https://github.com/bq/horus-fw).

Related to this device, Ciclop, a full DIY 3D Scanner, has been developed also from scratch. This device is hosted on [Ciclop GitHub](https://github.com/bq/ciclop).

## DIWO posts

* [Presentation](http://diwo.bq.com/en/presentacion-ciclop-horus/)  [[es](http://diwo.bq.com/presentacion-ciclop-horus/)]
* [3D Design](http://diwo.bq.com/en/ciclop-released/)  [[es](http://diwo.bq.com/ciclop-released/)]
* [Electronics](http://diwo.bq.com/en/zum-scan-released/)  [[es](http://diwo.bq.com/zum-scan-released/)]
* [Firmware](http://diwo.bq.com/en/horus-fw-released/)  [[es](http://diwo.bq.com/horus-fw-released/)]
* [Software](http://diwo.bq.com/en/horus-released/)  [[es](http://diwo.bq.com/horus-released/)]
* [Documentation](http://diwo.bq.com/en/documentation-ciclop-and-horus/) [[es](http://diwo.bq.com/documentation-ciclop-and-horus/)]

## Tutorials

### Install on Ubuntu

Horus 0.1.1 works in 14.04 and 14.10.

```
sudo add-apt-repository ppa:bqopensource/opencv
sudo add-apt-repository ppa:bqopensource/horus
sudo apt-get update
sudo apt-get install horus
```

If user has no access to serial port, execute:

```
sudo usermod -a -G dialout $USER
```

### Install on Windows

Horus 0.1.1 works in 7, 8 and 8.1

* [Camera driver](http://support.logitech.com/en_us/product/hd-webcam-c270)
* [Horus executable](http://storage.googleapis.com/bq-horus/releases/Horus_0.1.1.exe)

### Build custom OpenCV

#### Required packages
```
sudo apt-get install build-essential
sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev
sudo apt-get install python-dev python-numpy libtbb2 libtbb-dev libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev libv4l-dev libeigen3-dev
```

NOTE: for RPi2 it is needed not to install and build "tbb" libraries
```
wget -O ~/tbb43_20150316oss_src.tgz --no-check-certificate https://www.threadingbuildingblocks.org/sites/default/files/software_releases/source/tbb43_20150316oss_src.tgz
tar -xvzf tbb43_20150316oss_src.tgz
cd tbb43_20150316oss
make tbb CXXFLAGS="-DTBB_USE_GCC_BUILTINS=1 -D__TBB_64BIT_ATOMICS=0"
```

#### Getting source code

```
git clone https://github.com/bq/opencv.git
```

#### Building using cmake

```
cd opencv
mkdir release
cd release
```
For 32 bit
```
cmake -D CMAKE_C_FLAGS=-m32 -D CMAKE_CXX_FLAGS=-m32 -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=ON -D BUILD_NEW_PYTHON_SUPPORT=ON \ -D WITH_V4L=ON -D WITH_FFMPEG=OFF -D WITH_OPENGL=OFF -D BUILD_opencv_gpu=OFF -D BUILD_opencv_gpu=OFF -D BUILD_opencv_ocl=OFF -D BUILD_opencv_nonfree=OFF \ -D BUILD_opencv_stitching=OFF -D BUILD_opencv_superres=OFF -D BUILD_opencv_ts=OFF -D BUILD_opencv_videostab=OFF ..
```

For 64 bit
```
cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D WITH_TBB=ON -D BUILD_NEW_PYTHON_SUPPORT=ON \ -D WITH_V4L=ON -D WITH_FFMPEG=OFF -D WITH_OPENGL=OFF -D BUILD_opencv_gpu=OFF -D BUILD_opencv_gpu=OFF -D BUILD_opencv_ocl=OFF -D BUILD_opencv_nonfree=OFF \ -D BUILD_opencv_stitching=OFF -D BUILD_opencv_superres=OFF -D BUILD_opencv_ts=OFF -D BUILD_opencv_videostab=OFF ..
```

Then, execute:
```
make
sudo make install
```

## Videos

#### Calibration

##### Wizard
[![Calibración Ciclop mediante Wizard](http://img.youtube.com/vi/yCIbQQu2mFk/2.jpg)](http://www.youtube.com/watch?v=yCIbQQu2mFk)
##### Advanced Calibration
[![Calibración Ciclop mediante banco de trabajo Calibración](http://img.youtube.com/vi/egFqGi84SCM/2.jpg)](http://www.youtube.com/watch?v=egFqGi84SCM)

#### Scanning

##### Parameter adjustment
[![Ajuste Ciclop durante el escaneo](http://img.youtube.com/vi/G26KSaKQfWQ/2.jpg)](http://www.youtube.com/watch?v=G26KSaKQfWQ)
##### Scan light objects
[![Ciclop - Escaneando objetos claros](http://img.youtube.com/vi/ccW__z8OA6A/2.jpg)](http://www.youtube.com/watch?v=ccW__z8OA6A)
##### Scan dark objects
[![Ciclop - Escaneando objetos oscuros](http://img.youtube.com/vi/lfti5pCYxR4/2.jpg)](http://www.youtube.com/watch?v=lfti5pCYxR4)
##### Scan red objects
[![Ciclop - Escaneando objetos rojos](http://img.youtube.com/vi/ToPjXYR3Iks/2.jpg)](http://www.youtube.com/watch?v=ToPjXYR3Iks)
