解压system.img
1. out/host/linux_x86/bin目录下获取make_ext4fs、simg2img、mkusering.sh

2. simg2img  system.img  system.img.ext4

3. sudo mount -t ext4 -o loop  system.img.ext4 tmp (解包)

4. sudo make_ext4fs -s -l 239M -a system system.img tmp （打包）

odex dex smali jar之间装换

0 java -jar ~/work/tools/smali/oat2dex.jar boot boot-dir(decode all boot's oat includes framework)

1 baksmali x xxxx.odex -d arm -o xxxx/fromodex (arm dir contains all boot-xxx.oat files)

2 smali assemble xxxx/fromodex -o xxxx/classes.dex (now get a dex from odex)

3 zip -m xxxx-nodex.apk classes.dex (pack dex into apk)

4 d2j-dex2jar.sh xxxx/classes.dex -o xxxx/classes.jar (translate dex to jar for reading)

5 ./dexpatcher [--multi-dex] --api-level 23 -o dir framework-classes2.dex (如果是N以上的库，需要装换一下)

android wear移植内容：

1. GMS包：gms, gsf, wear.app(watch), wear.app(phone)。需要把gms中的so放好。

2. wear.app依赖 clockwork-system.jar, com.google.android.wearable.jar, ClockworkSettings.apk(数据库), /etc/sysconfig/cn_google_features.xml(国内)

3. 设为手表，需要SystemServer.java+WearConnectivityService; /system/framework/wear-service.jar; /system//watch_features.xml， /system/lib/libwear-bluetooth-jni.so， build/../core_minimal.mk(将wear-service.jar加入SYSTEMSERVERCLASSPATH), frameworks/base/core/res/res/values/config.xml（config_defaultUiModeType）

4 sysproxyd sysproxy sysproxyd.te kernel+CONFIG_IFB=y /etc/init/sysproxyd.rc(mode 644)



In system/app goes:

-ClockworkFlashlight
-ClockworkFrameworkPackageStubs
-ClockworkPhotosWatchFace
- GoogleTTSPrebuiltWearable
- PrebuiltBugleWearable
-PrebuiltDeskClockMicroApp
-RemindersPrebuiltWearable
-TranslatePrebuiltWearable

In system/etc/permissions goes: 

-clockwork-system.xml
-com.google.android.wearable.xml

In system/framework goes: 

-clockwork-system.jar
-com.google.android.wearable.jar

In system/priv-app goes: 

-ClockworkAmbient
-ClockworkBugReportSender
-ClockworkCMAS
-ClockworkHomeGoogle
-ClockworkPhone
-ClockworkSettings
-ClockworkSetup
-ClockworkSystemUI
-PrebuiltGmsCoreForClockworkWearable
-PrebuiltWearsky
-WristGestureTutorial



content://com.google.android.wearable.settings/ambient_config

/etc/sysconfig/cn_google_features.xml



important logs:
com.google.android.gms.persistent -> WearableService: onConnectedNodes: [Node{
