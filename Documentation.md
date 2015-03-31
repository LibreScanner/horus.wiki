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

* [Documentations](http://diwo.bq.com/en/documentation-ciclop-and-horus/) [[es](http://diwo.bq.com/documentation-ciclop-and-horus/)]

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

## Videos

(coming soon)
