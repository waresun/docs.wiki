# MTK
## Power key

`drivers/misc/mediatek/power:`

1. `module_platform_driver(pmic_mt6397_driver);`

2. `pmic_mt6397_driver = {.probe  = pmic_mt6397_probe,}`

3. `pmic_mt6397_probe(struct platform_device *pdev){mt6397_irq_handler_init(chip);}`

4. 

    `mt6397_irq_handler_init(struct mt6397_chip_priv *chip){`

    `for(data in mt6397_irqs) {`

    `request_threaded_irq(data->irq_id, NULL, data->action_fn)`

    `}}`
5.

    `mt6397_irqs[] = {{`

    `.name = "mt6397_pwrkey",`

    `.irq_id = MT6397_IRQ_PWRKEY,`

    `.action_fn = pwrkey_int_handler`

    `},}`

6. `pwrkey_int_handler(int irq, void *dev_id) { kpd_pwrkey_pmic_handler(0x1); }`

`drivers/input/keyboard/mediatek:`

7. `kpd_pwrkey_pmic_handler(unsigned long pressed) {kpd_pmic_pwrkey_hal(pressed);}`

8. `kpd_pmic_pwrkey_hal(unsigned long pressed) {input_report_key(kpd_input_dev, kpd_dts_data.kpd_sw_pwrkey, pressed);}`

## LEDS
above kernel, HAL has /sys/class/leds, power service has light service as local service. light service know HAL

`drivers/misc/mediatek/leds:`

1. `late_initcall(bct3399_led_init);`

2. `platform_driver_register(&bct3399_led_driver);`

3. `.probe          = bct3399_led_probe,`
4.

       `static int bct3399_led_probe(struct platform_device *pdev){`

       `led_classdev_register(&pdev->dev, &bct3399_red_led);`

       `}`
5.

       `static struct led_classdev bct3399_blue_led = {`

        `.name           = "bct3399_blue",`

        `.brightness_set = bct3399_blue_set,`

       `};`

6. `bct_set_channel_blue_brightness(value);`

7. `bct3299_write_byte`

8. `bct3299/bct_mtk_eng binary`

`drivers/leds:`

1. static DEVICE_ATTR_RW(brightness);
2.

       brightness_store(struct device *dev..) {

       __led_set_brightness(led_cdev, state);

       }
3.

       __led_set_brightness() {

       led_cdev->brightness_set(led_cdev, value);

       }
# 附录

## 1. 给内核设备驱动增加sysfs调试文件：

第一步：分别实现读和写的方法，命名规范是"文件名_show"和"文件名_store"。

    `static ssize_t <filename>_show(struct device *dev, struct device_attribute *attr, char *buf)`

    `static ssize_t <filename>_store(struct device *dev, struct device_attribute *attr, const char *buf, size_t count)`
第二步：用宏构造相关结构体。（整体替换<filename>为需要增加的文件名）

    `#define DEVICE_ATTR_RW(_name) \  `
    `struct device_attribute dev_attr_##_name = __ATTR_RW(_name)  `

    `#define __ATTR_RW(_name) __ATTR(_name, (S_IWUSR | S_IRUGO),     \  `
         `_name##_show, _name##_store)  `

    `#define __ATTR(_name, _mode, _show, _store) {               \  `
        `.attr = {.name = __stringify(_name), .mode = _mode },       \  `
        `.show   = _show,                        \  `
        `.store  = _store,                       \  `
    `} `
第三步：在驱动程序的入口和结束的地方分别创建和删除文件，其中attr的名字应该是dev_attr_##_name处理后的名字，即dev_attr_<filename>。

    `void device_remove_file (struct device * dev, struct device_attribute * attr);`

    `int device_create_file (struct device * dev, const struct device_attribute * attr);`


## 2. 对于实现一个linux下的设备驱动，可以划分为两大步：
1、设备注册；
2、驱动注册。
 
当然，其中还有一些细节问题：
1、驱动的probe函数
2、驱动和设备是怎么进行绑定的。


make -j4 -C common/kernel-3.18 O=/home/sunwei/work/ares/out/target/product/em_tf100_l3mme/obj/KERNEL_OBJ ARCH=arm64 CROSS_COMPILE=/home/sunwei/work/ares/prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin/aarch64-linux-android- ROOTDIR=/home/sunwei/work/ares  ../../../drivers/misc/mediatek/.vendor/em_tf100_l3mme/kernel-3.18/configs/em_tf100_l3mme_defconfig


make -j20 -C kernel O=../out/target/product/venus/obj/KERNEL_OBJ ARCH=arm CROSS_COMPILE=/home/sunwei/venus/prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- msm8909-1gb_defconfig