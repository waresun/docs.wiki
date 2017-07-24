1 baksmali x xxxx.odex -d arm -o xxxx/fromodex (arm dir contains all boot-xxx.oat files)

2 smali assemble xxxx/fromodex -o xxxx/classes.dex (now get a dex from odex)

3 zip -m xxxx-nodex.apk classes.dex (pack dex into apk)

4 d2j-dex2jar.sh xxxx/classes.dex -o xxxx/classes.jar (translate dex to jar for reading)

5 sysproxyd sysproxy sysproxyd.te kernel+CONFIG_IFB=y

6 SystemServer.java+WearConnectivityService; /system/framework/wear-service.jar; /system//watch_features.xml 

7 /system/lib/libwear-bluetooth-jni.so

8 /system/pri-app/ClockworkSettings

9 com.google.android.gms_10.2.98_.apk com.google.android.gsf_7.1.1-25_minAPI25.apk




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



