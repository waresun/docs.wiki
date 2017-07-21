baksmali x xxxx.odex -d arm -o xxxx/fromodex (arm dir contains all boot-xxx.oat files)
smali assemble xxxx/fromodex -o xxxx/classes.dex (now get a dex from odex)
zip -m xxxx-nodex.apk classes.dex (pack dex into apk)
d2j-dex2jar.sh xxxx/classes.dex -o xxxx/classes.jar (translate dex to jar for reading)

sysproxyd sysproxy sysproxyd.te kernel+CONFIG_IFB=y
SystemServer.java+WearConnectivityService; /system/framework/wear-service.jar; /system//watch_features.xml /system/lib/libwear-bluetooth-jni.so
/system/pri-app/ClockworkSettings

