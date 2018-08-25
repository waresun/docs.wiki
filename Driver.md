# MTK
## Power key

`drivers/misc/mediatek/power:`

`module_platform_driver(pmic_mt6397_driver);`

`pmic_mt6397_driver = {.probe  = pmic_mt6397_probe,}`

`pmic_mt6397_probe(struct platform_device *pdev){mt6397_irq_handler_init(chip);}`

`mt6397_irq_handler_init(struct mt6397_chip_priv *chip){for(data in mt6397_irqs) {request_threaded_irq(data->irq_id, NULL, data->action_fn)}}`

`mt6397_irqs[] = {{ .name = "mt6397_pwrkey", .irq_id = MT6397_IRQ_PWRKEY, .action_fn = pwrkey_int_handler },}`

`pwrkey_int_handler(int irq, void *dev_id) { kpd_pwrkey_pmic_handler(0x1); }`

`drivers/input/keyboard/mediatek:`

`kpd_pwrkey_pmic_handler(unsigned long pressed) {kpd_pmic_pwrkey_hal(pressed);}`

`kpd_pmic_pwrkey_hal(unsigned long pressed) {nput_report_key(kpd_input_dev, kpd_dts_data.kpd_sw_pwrkey, pressed);}`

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