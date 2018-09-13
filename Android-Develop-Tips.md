# 1. native log out:

API defines in system/core/include/cutils/log.h

NDEBUG 是总开关，默认在编译参数中加入

打开ALOGV: #define LOG_NDEBUG 0

打开ALOGI：#define LOG_NIDEBUG 0

打开ALOGD：#define LOG_NDDEBUG 0

打开全部LOG：#undef NDEBUG

# 2. start/stop system

adb shell start or stop -->  /system/bin/start or stop  --> toolbox --> ctrl-start or stop

# 3. Direct Boot Mode

android:directBootAware标志位如何生效：

            startPersistentApps(PackageManager.MATCH_DIRECT_BOOT_AWARE); //when systemReady

     /**
     * Update given flags based on encryption status of current user when queryIntentActivitiesInternal
     */

            if (getUserManagerInternal().isUserUnlockingOrUnlocked(userId)) {
                flags |= PackageManager.MATCH_DIRECT_BOOT_AWARE | MATCH_DIRECT_BOOT_UNAWARE;
            } else {
                flags |= PackageManager.MATCH_DIRECT_BOOT_AWARE;
            }
