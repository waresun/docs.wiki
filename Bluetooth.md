# 代码数据分布

* packages/apps/Settings/src/com/android/settings/bluetooth

* frameworks/base/core/java/android/bluetooth 

from here to bluetooth via bluetooth_manager

* frameworks/base/services/core/java/com/android/server/

provide binder service bluetooth_manager

* packages/apps/Bluetooth

channel to bt stack

* hardware/libhardware/include/hardware/bluetooth.h
* hardware/qcom/bt

find bluetooth.default.so

* /system/bt

1. bt stack
   btif hal interface bluetooth.c
2. BTM_DEF_LOCAL_NAME default name
3. file storage
   btif/src/btif_config.c: CONFIG_FILE_PATH = "/data/misc/bluedroid/bt_config.conf";
