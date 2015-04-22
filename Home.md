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
***Kernel***<br>
See [official instruction](http://wiki.solid-run.com/Building_the_kernel_and_u-boot_for_the_CuBox-i_and_the_HummingBoard).
<br><br>
**note:**<br>
If you want to increase encoder performance, you should enable CONFIG_MX6_VPU_328M or CONFIG_MX6_VPU_352M.
<br>
i.MX6S/DL -> CONFIG_MX6_VPU_328M  
i.MX6D/Q -> CONFIG_MX6_VPU_352M  

    CONFIG_MX6_VPU_328M(Prompt: MX6 VPU 328M)  
    CONFIG_MX6_VPU_352M(Prompt: MX6 VPU 352M)  
     -> Device Drivers  
      -> MXC support drivers  
       -> MXC VPU(Video Processing Unit) support  
        -> Support for MXC VPU(Video Processing Unit)  

***
***gstreamer-imx***<br>
https://github.com/n-aizu/gstreamer-imx.git
<br>
branch:picam
<br>
Userland example:ArchLinux<br>
([Buildroot installation](Buildroot))

**Install package**<br>

    pacman -S gpu-viv-bin-mx6q-fb firmware-imx libfslvpuwrap linux-headers-imx6-cubox-dt python2 gcc pkg-config
    pacman -S gstreamer gst-plugins-good gst-plugins-bad gst-plugins-base gst-libav gst-vaapi

**Build, install and uninstall**<br>

On Hummingboard:

    export PKG_CONFIG_PATH='/opt/fsl/lib/pkgconfig'
    export LDFLAGS='-L/opt/fsl/lib'
    export CPPFLAGS='-I/opt/fsl/include'
    python2 ./waf configure --prefix=/usr --kernel-headers=/usr/include --egl-platform=fb
    python2 waf build
    python2 waf install

uninstall:

    python2 waf uninstall

**note:**<br>
It is necessary to save configured source tree to uninstall.

### Raspberry Pi Camera usage
**Capturing**<br>

preparation:<br>
load virtual framebuffer driver and check fb number.

    modprobe vfb_phymem

example)

    # ls -l /dev/fb*
    crw-rw-rw- 1 root video 29, 0 Apr  5 08:28 /dev/fb0
    crw-rw-rw- 1 root video 29, 1 Apr  5 08:28 /dev/fb1
    # modprobe vfb_phymem
    # ls -l /dev/fb*
    crw-rw-rw- 1 root video 29, 0 Apr  5 08:28 /dev/fb0
    crw-rw-rw- 1 root video 29, 1 Apr  5 08:28 /dev/fb1
    crw-rw-rw- 1 root video 29, 2 Apr  5 08:29 /dev/fb2 <--- virtual framebuffer device
Save in file:<br>
```
gst-launch-1.0 imxv4l2src capture-mode=5 capture-format=1 fps-n=30 ! \
video/x-bayer,width=960,height=720 ! queue ! \
imxbayer fbnum=2 fbset=1 extbuf=1 red=1.15 green=1.0 blue=1.25 chrom=140 ! \
video/x-raw,format=I420,width=960,height=720 ! queue ! \
imxvpuenc_h264 idr-interval=16  quant-param=20 ! queue ! h264parse ! mpegtsmux ! filesink location=testh264.mts sync=false
```
**note:**<br>
Set width/height parametor appropriately(supported width/height are shown below).<br>

If you are going to capture a high-resolution(width >= 1024) video, you should use imxbayer1sthalf/imxbayer2ndhalf plugins.

```
gst-launch-1.0 imxv4l2src capture-mode=2 capture-format=1 fps-n=30 queue-size=10 ! \
video/x-bayer,width=1920,height=1080 ! queue ! \
imxbayer1sthalf fbnum=2 fbset=1 extbuf=1 red=1.15 green=1.0 blue=1.25 chrom=140 ! queue ! \
imxbayer2ndhalf fbnum=2 ! queue ! \
video/x-raw,format=I420,width=1920,height=1080 ! queue ! \
imxvpuenc_h264 idr-interval=16  quant-param=20 ! queue ! h264parse ! mpegtsmux ! filesink location=testh264.mts sync=false
```

**note:**<br>
These plugins are very tricky and ugly implementation.<br>
It is necessary to use imxbayer1sthalf and imxbayer2ndhalf together.<br>
And It is necessary to link imxbayer1sthalf and imxbayer2ndhalf with queue element.<br>
Other usage is not allowed.<br>

These plugins uses memory wastefully. <br>
If you uses these plugins, caputuring latency increases but fps improves.<br>

Actual fps is under 30 when resolution is 1920x1080.

**parametors**

    *capture-mode
    Resolution setting.
     - 0:1280x960
     - 1:1280x720
     - 2:1920x1080
     - 3:640x480
     - 4:1024x768
     - 5:960x720
     - 6:640x480(narrow angle of view)
    
    *capture-format
    Camera data format.
     - 0:V4L2_PIX_FMT_YUV420
     - 1:V4L2_PIX_FMT_SBGGR8(OV5647 use this format)
    
    *fps-n
    FPS(15 or 30).
    
    *fbnum
    Framebuffer device number(/dev/fbN).
    
    *fbset
    Call ioctl(FBIOPUT_VSCREENINFO) before start capturing.
    If you change resolution, must set "fbset=1".
     - 0:not call ioctl
     - 1:call ioctl
    
    *extbuf
    Use OV5647 driver's extended buffer.
    (commit:12e23959583adf5dbaac31b8ab09dc8c3a8328b5)
    If you use imxbayer plugin with other camera driver, you must set "extbuf=0".
     - 0:not use extended buffer
     - 1:use extended buffer
    
    *red/green/blue
    Color filter value.
    
    *chrom
    Pre-filled V plane value for texture. It means almost the brightness.
    (https://community.freescale.com/message/343739#343739)
    
Screen preview:<br>
```
gst-launch-1.0 imxv4l2src capture-mode=0 capture-format=1 fps-n=30 ! \
video/x-bayer,width=1280,height=960 ! queue ! \
imxbayer fbnum=0 extbuf=1 red=1.15 green=1.0 blue=1.25 chrom=140 ! \
video/x-raw,format=I420,width=1280,height=960 ! filesink location=/dev/null sync=false
```

**note:**<br>
Set real display's framebuffer number to fbnum and do not set fbset parametors.

***

**Resolution setting for other software(not support VIDIOC_S_PARM ioctl)**<br>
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
<br>960x720:<br>
``
echo 5 > /sys/bus/i2c/devices/0-0036/ov5647_mode
``
<br>640x480(narrow angle of view):<br>
``
echo 6 > /sys/bus/i2c/devices/0-0036/ov5647_mode
``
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
An alternative option to modify quality is "bitrate". The unit of this option is KiB.<br>
```
imxvpuenc_h264 idr-interval=16 bitrate=16384
```

***

### Link
* [OV5647 data sheet](http://www.dragonwake.com/download/camera/ov5647/ov5647_full.pdf)
* [Original patch set](https://community.freescale.com/message/348842#348842)
* [VPU clock patch](https://community.freescale.com/thread/335603)
* Other Freescale community threads
 - ["Some Experience When Enable MIPI Camera"](https://community.freescale.com/message/328301)
 - ["IPU - bayer pattern conversion"](https://community.freescale.com/thread/302769)
 - ["How to insert GPU shading between camera capture and preview window"](https://community.freescale.com/thread/309817)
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
* GPU shader code for demosaicing
 - [Efficient, high-quality Bayer demosaic filtering on GPUs](http://graphics.cs.williams.edu/papers/BayerJGT09/)