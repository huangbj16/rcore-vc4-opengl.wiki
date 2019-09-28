# 前期调研

根据我们的调研，前期工作分为三部分。

### rcore在Raspberry Pi上的移植 (by 贾越凯)
平台：Raspberry Pi 3

进展：

在Raspberry Pi 3上实现了FrameBuffer，可以通过内核代码写FrameBuffer的方式在屏幕上画图。

### ucore-plus在Raspberry Pi上对VideoCore IV GPU和OpenGL的支持 (by 贾越凯)
平台：Raspberry Pi Zero

进展：

使用Rust实现了VideoCore IV GPU的驱动程序（在内核态和用户态下），补充了需要的syscall；
完成了一部分OpenGL的接口（另有一部分使用CPU实现尚未合并），可以在用户态调用OpenGL的API画3D图。

1. [Raspberry PI Zero V1.2](https://www.raspberrypi.org/products/raspberry-pi-zero/)，片上系统为 Broadcom BCM2835，包含一块 ARM1176JZF-S CPU 和 VideoCore IV GPU(VC4)，包含两个 Micro USB 接口(电源和数据)，一个 Mini HDMI 接口，可以使用串口进行通信

2. Mailbox：ARM CPU和VC4 GPU之间的信息通道，获得framebuffer大小

3. framebuffer:
   1. 向屏幕中输出字符
   2. 系统调用：
      1. open ("fb:0")
      2. ioctl
      3. mmap
   3. VFS设备

### Linux系统在Raspberry Pi上对VideoCore IV GPU的支持 (by Linux Developer Eric Anholt)
平台：Raspberry Pi上Linux系统

进展：

最早是hackdriver，它使用 mmap 使得能够在用户态访问 V3D IO 地址和显存地址，将内存中的一段区域作为 framebuffer 进行绘制，并将渲染的结果(一个彩色三角形) dump 到文件中。

然后是在Linux内核中完成了对VideoCore IV的支持，包括DRM和Mesa。DRM(Direct Rendering Manager) 是对GPU进行动态调度的子系统。Mesa3D 是开源的 OpenGL (ES) 实现，它将 OpenGL 函数翻译为 GPU 命令，通过 ioctl 传给 DRM 来完成绘制。

# 文献阅读

以下是我们调研的文献：

[uCore plus 上 VideoCore IV 显卡驱动的移植与 OpenGL ES 的实现](https://github.com/oscourse-tsinghua/OS2018spring-projects-g14/blob/master/report/final/doc.md)

[Mesa support for VC4](https://github.com/mesa3d/mesa/tree/master/src/gallium/drivers/vc4)

[Linux DRM support for VC4](https://github.com/raspberrypi/linux/tree/rpi-4.14.y/drivers/gpu/drm/vc4)

[hackdriver](https://github.com/phire/hackdriver)

[rCore offcial project](https://github.com/rcore-os/rCore)

[Raspberry Pi 3B+ Introduction](https://www.raspberrypi.org/products/raspberry-pi-3-model-b-plus/)

[VideoCore IV Documentation](https://docs.broadcom.com/docs-and-downloads/docs/support/videocore/VideoCoreIV-AG100-R.pdf)