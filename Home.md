Kernel tree for SolidRun's HummingBoard.
### Branch
* linux-linaro-lsk-v3.14-mx6-picam
 - Based on original SolidRun's kernel tree
 - Support for Raspberry Pi Camera module rev1.3 is added
* linux-linaro-lsk-v3.14-mx6-misc
 - Based on linux-linaro-lsk-v3.14-mx6-picam
 - Mainline stable 3.14 branch is merged
 - Misc patches are merged

### Installation
See [official instruction](http://wiki.solid-run.com/Building_the_kernel_and_u-boot_for_the_CuBox-i_and_the_HummingBoard).

### Raspberry Pi Camera usage
Userland example:ArchLinux<br>

***

**Install package**<br>
``
pacman -S gstreamer gst-imx gst-plugins-good gst-plugins-bad gst-plugins-base gst-libav gst-vaapi firmware-imx
``
<br>

***

**Resolution setting**<br>
1280x960:<br>
``
echo 0 > /sys/bus/i2c/devices/0-0036/ov5647_mode
``
<br>1280x720:<br>
``
echo 1 > /sys/bus/i2c/devices/0-0036/ov5647_mode
``
<br>1920x1080:<br>
``
echo 2 > /sys/bus/i2c/devices/0-0036/ov5647_mode
``
<br>640x480:<br>
``
echo 3 > /sys/bus/i2c/devices/0-0036/ov5647_mode
``
<br>1024x768(default):<br>
``
echo 4 > /sys/bus/i2c/devices/0-0036/ov5647_mode
``
<br>**note:**<br>
gstreamer-imx's option "capture-mode" doesn't work, because gstreamer-imx doesn't support bayer format camera censor.<br>
So sysfs interface is necessary to change resolution.

***

**Capturing**<br>
Screen preview:<br>
```
gst-launch-1.0 v4l2src device="/dev/video0" ! video/x-bayer,width=1024,height=768,framerate=30/1 ! \
queue ! bayer2rgb ! imxipuvideotransform ! fbdevsink
```
<br>
**note:**<br>
Set width/height/framerate parameter appropriately(framerate:15 or 30fps)

<br>
Save in file:<br>
1024x768 or 640x480<br>
```
gst-launch-1.0 v4l2src device="/dev/video0" ! video/x-bayer,width=1024,height=768,framerate=30/1 ! \
queue ! bayer2rgb ! imxipuvideotransform ! queue ! imxvpuenc_h264 idr-interval=16 ! h264parse ! \
mpegtsmux ! filesink location=testh264.mts
```
<br><br>
1280x960 or 1280x720<br>
```
gst-launch-1.0 v4l2src device="/dev/video0" ! video/x-bayer,width=1280,height=960,framerate=15/1 ! \
queue ! bayer2rgb ! imxipuvideotransform ! queue ! video/x-raw,format=Y444,width=1280,height=960 ! \
imxvpuenc_mjpeg ! avimux ! filesink location=test.avi
```
<br>
**note:**<br>
gstreamer-imx's element "imxipuvideotransform" has [issue on processing image larger than 1024x1024](https://github.com/Freescale/gstreamer-imx/issues/27).<br>
Only Motion JPEG 15fps encoding works.<br>

<br>
1920x1080 or 1280x960 or 1280x720<br>
```
gst-launch-1.0 v4l2src device="/dev/video0" ! video/x-bayer,width=1920,height=1080,framerate=30/1 ! \
queue ! bayer2rgb ! queue ! videoconvert ! queue ! imxvpuenc_h264 idr-interval=16 quant-param=15 ! \
h264parse ! mpegtsmux ! filesink location=testh264.mts
```
**note:**<br>
Actual fps is very low(if captured with 1280x720, a moderate fps is provided). Root cause is color conversion(bayer2rgb, videoconvert) bottleneck.
***
**reading/writing I2C registers**<br>
Read a register by setting the register:
```
/sys/bus/i2c/devices/0-0036# echo 3002 > ov5647_reg
/sys/bus/i2c/devices/0-0036# cat ov5647_reg
ov5647[0x3002]=0x1c
```
<br>
Write a register using regnum=value (in hex):
```
/sys/bus/i2c/devices/0-0036# echo 3603=1f > ov5647_reg
/sys/bus/i2c/devices/0-0036# cat ov5647_reg
ov5647[0x3603]=0x1f
```
**note:**<br>
It is necessary to power on pi camera to read/write i2c registers(in other words, It is necessary to start capturing).<br>
Color setting registers are 0x5800~0x583d
***
**Etc**<br><br>
**Camera module version**<br>
There are a number of vendors selling Raspberry Pi Camera module.<br>
It is reported that there is camera module which doesn't work on HummingBoard.<br>
[SainSmart's camera module](http://www.sainsmart.com/raspberry-pi/raspberry-pi-camera-module-board-5mp-webcam-video-1080p-720p.html) works on HummingBoard.
<br><br>

**imxvpuenc_h264 video quality**<br>
gstreamer-imx's element imxvpuenc_h264 has "quant-param" option. This option controls video quality and data size.<br>
When a quant-param value is '0', video quality is the highest.<br>

***

### Link
* [OV5647 data sheet](http://www.dragonwake.com/download/camera/ov5647/ov5647_full.pdf)
* [Original patch set](https://community.freescale.com/message/348842#348842)
* Other Freescale community threads
 - ["Some Experience When Enable MIPI Camera"](https://community.freescale.com/message/328301)
 - ["IPU - bayer pattern conversion"](https://community.freescale.com/thread/302769)
* [GStreamer i.MX6 Pipelines](https://community.freescale.com/docs/DOC-93387)
* ["[gst-imx] How to use gstreamer on the quad wandboard?"](http://archlinuxarm.org/forum/viewtopic.php?f=45&t=7848)
* [gstreamer-imx repository](https://github.com/Freescale/gstreamer-imx)
* [Boundary Devices linux-imx6 kernel tree](https://github.com/boundarydevices/linux-imx6/tree/boundary-imx_3.10.17_1.0.2_ga)
 - Some patches are cherry-picked from this tree.
* Raspberry Pi community threads
 - ["CSI Connector Pinout"](http://www.raspberrypi.org/forums/viewtopic.php?f=43&t=61082)
 - ["low-level interfacing to OV5647"](http://www.raspberrypi.org/forums/viewtopic.php?t=47798&p=375566)
* Other OV5647 driver implementations
 - [Android msm](https://android.googlesource.com/kernel/msm/+/android-msm-hammerhead-3.4-kk-fr2/drivers/media/platform/msm/camera_v1/ov5647_reg.c)
 - [linux-sunxi](http://dl.linux-sunxi.org/SDK/A80/A80_SDK_20140728_stripped/lichee/linux-3.4/drivers/media/video/sunxi-vfe/device/ov5647_mipi.c)