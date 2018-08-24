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