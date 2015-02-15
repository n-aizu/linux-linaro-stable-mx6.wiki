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
1920x1080<br>
```
gst-launch-1.0 v4l2src device="/dev/video0" ! video/x-bayer,width=1920,height=1080,framerate=30/1 ! \
queue ! bayer2rgb ! queue ! videoconvert ! queue ! imxvpuenc_h264 idr-interval=16 quant-param=15 ! \
h264parse ! mpegtsmux ! filesink location=testh264.mts
```
**note:**<br>
Actual fps is very low. Root cause is color conversion(bayer2rgb, videoconvert) bottleneck.