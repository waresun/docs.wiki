Driver:
1. 已知两种类型摄像头：uvc,DVP/MIPI（CMOS）。

UVC驱动位于drivers/media/video/uvc(Documentation/video4linux/uvcvideo.txt)。CMOS驱动由厂家提供。驱动接口分为硬件接口和软件接口

2. 硬件接口比较：

uvc是usb设备。DVP/MIPI摄像头控制硬件接口是I2C，数据硬件接口是使用DVP接口还是MIPI则由FIMC驱动控制。

3. 软件接口比较：

UVC也实现了V4L2接口，所以既可以使用libuvc库编程也可以通过V4L2接口编程

DVP/MIPI软件接口有FIMC，V4L2, I2C接口。摄像头驱动是如何配置这三个接口呢？

4. DVP/MIPI驱动开发

4.1 平台数据中定义3个数据结构fimc_plat，s3c_platform_camera（字段type取值DVP/MIPI,i2c_busnum取值I2C总线编号)，i2c_board_info。当平台代码注册fimc_plat后FIMC驱动在probe函数中会获取到平台camera信息，再调用v4l2_i2c_new_subdev_board函数向I2C总线添加一个i2c设备，且向v4l2子系统注册一个v4l2子设备（sub-dev）。

4.2 驱动匹配平台数据，调用i2c_add_driver提供i2c驱动的probe函数，probe函数创建subdev，且调用v4l2_i2c_subdev_init(sd, client, &ov9650_ops)这个函数把v4l2-subdev和i2c_client互相关联起来(工具函数v4l2_get_subdevdata和i2c_get_clientdata)。以后v4L2接口的v4l2_subdev_call都会落实到i2c函数上(i2c_master_send，i2c_transfer)。总结就是驱动实现：i2c之driver的probe函数，v4L2的ops和ctrls，i2c函数调用，reg各种值。