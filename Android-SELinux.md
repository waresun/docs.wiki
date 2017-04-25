1. 调试命令

       adb shell dmesg |grep avc|grep xxxx

第二个grep可选，内容是访问者或者资源名。输出如下：

    <36>[47795.066479][04-24_21:04:42 UTC] type=1400 audit(1493067882.769:2105): avc: denied { execute } for pid=14454 comm="supervisor" path="/dev/__properties__" dev="tmpfs" ino=10869 scontext=u:r:untrusted_app:s0:c512,c768 tcontext=u:object_r:properties_device:s0 tclass=file permissive=0

2. 为target设置权限
* 如果需要，在/device/vendorname/..../device.te中添加device的type
     type  fm_radio_device, dev_type;
* 接着，在/device/vendorname/..../file_contexts中为资源打label,如上例rm_radio_device.
* 在源的te中使用allow,如上例中的/device/vendorname/..../supervisor.te

3. 增加service权限
* 在service.te中添加service的type
    type colormode_service, app_api_service, system_server_service, service_manager_type;
* 接着，在service_contexts中打label
    leuicolormode                             u:object_r:colormode_service:s0
* 如果需要，接着在system_server.te中授权。比如上例中，system_server.te已经有了
    external/sepolicy/system_server.te:395:allow system_server system_server_service:service_manager { add find };

4. external/sepolicy/seapp_contexts