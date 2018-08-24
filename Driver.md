# MTK
## Power key

`drivers/misc/mediatek/power:`

`module_platform_driver(pmic_mt6397_driver);`

`pmic_mt6397_driver = {.probe  = pmic_mt6397_probe,}`

`pmic_mt6397_probe(struct platform_device *pdev){mt6397_irq_handler_init(chip);}`

`mt6397_irq_handler_init(struct mt6397_chip_priv *chip){for(data in mt6397_irqs) {request_threaded_irq(data->irq_id, NULL, data->action_fn)}}`