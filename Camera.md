Driver:
1. 已知两种类型摄像头：uvc,DVP/MIPI（CMOS）。

UVC驱动位于drivers/media/video/uvc(Documentation/video4linux/uvcvideo.txt)。CMOS驱动由厂家提供。驱动接口分为硬件接口和软件接口

2. 硬件接口比较：

uvc是usb设备。DVP/MIPI摄像头控制硬件接口是I2C，数据硬件接口是使用DVP接口还是MIPI则由FIMC驱动控制。

3. 软件接口：

UVC也实现了V4L2接口，所以既可以使用libuvc库编程也可以通过V4L2接口编程

DVP/MIPI软件接口有FIMC，V4L2, I2C接口。平台数据中定义fimc_plat，s3c_platform_camera，i2c_board_info。平台代码注册fimc_plat后FIMC驱动在probe函数中获取到平台camera信息，调用v4l2_i2c_new_subdev_board向I2C总线添加一个i2c设备，然后向v4l2子系统注册一个v4l2子设备（sub-dev）。