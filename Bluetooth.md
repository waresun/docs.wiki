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







bta/dm/bta_dm_act.c(蓝牙设备的DevClass): 

BTM_SetDeviceClass (dev_class); 默认值在BTA_DM_COD常量中


stack/btu/btu_hcif.c:
** Function         btu_hcif_send_cmd
**
** Description      This function is called to send commands to the Host Controller.

hci_layer_get_interface()->transmit_command

hci/src/hci_layer.c:
Android BlueDroid分析: OSI中的reactor的实现与使用分析
transmit_command->fixed_queue_enqueue
event_command_ready(fixed_queue_dequeue)->"packet_fragmenter->fragment_and_dispatch"->transmit_fragment--->hal->transmit_data

hci/src/hci_hal_mct.c:
transmit_data--->vendor

stack/include/hcidefs.h:
Definitions for Link Control Commands


## Control log out:
/etc/bluetooth/bt_stack.conf

btsnoop hci log：bt_stack.conf可以设置hci log文件路径，生成的log用wireshark分析。

## UUIDS
1. 写BTM_AddEirService

`bta_dm_eir_update_uuid do BTM_AddEirService`

`bta_sys_eir_register(bta_dm_eir_update_uuid)`

`bta_sys_add_uuid is the final api to BTM_AddEirService`

2. 读BTM_GetEirSupportedServices

3. service of uuids

`btif_enable_service is the api to enable service of uuids`

`btif_dm_execute_service_request do btif_in_execute_service_request task and send the UUID_PROPERTY_CHANGED event to the upper layer`

Reference:
1. [ATT packet size](https://punchthrough.com/pt-blog-post/maximizing-ble-throughput-part-2-use-larger-att-mtu/)