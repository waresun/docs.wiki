## 一：UID，和GroupID的android特殊处理
system_core/include/private/android_filesystem_config.h定义UID和名字的映射关系

    #define AID_ROOT 0 /* traditional unix root user */

    #define AID_SYSTEM 1000 /* system server */

    static const struct android_id_info android_ids[] = 

        { { "root", AID_ROOT, },

          { "system",        AID_SYSTEM, },

        ...

bionic/libc/bionic/stubs.cpp则fake了uid/gid到pwd的接口，所以android没有pwd文件

## 二 UId/Gids的分配（涉及到permissions）
1. init进程是root权限
2. init从init.rc中fork的进程通过setuid/setgid修改uid/gid，uid/gid在init.rc的脚本中定义，例如

        service servicemanager /system/bin/servicemanager
            class core
            user system
            group system

3. init启动的system server进程也通过setuid/setgid修改uid/gid，但是uid/gid写死在函数参数里

        --setuid=1000,--setgid=1000,--setgroups=1001,1002,1003,1004,1005,1006,1007,1008,1009,1010,3001,3002,3003,--capabilities=130104352,130104352

    capabilities指定了它具有部分root权限

4. 用户程序的uid/gid在安装时分配

The UID of an application does not depends on the set of the permissions. In general case, during the installation PackageManager assigns a unique UID to an applicatioin from a set [FIRST_APPLICATION_UID; LAST_APPLICATION_UID]
set of GIDs (group ids) that is assigned to an application based on the permissions. For instance, to limit access of applications to network interface a special patch has been added to Linux kernel, which allows a process to create net sockets only if this process has a special hardcoded GID. Thus, during the installation of an application if a user accepts the permission "android.permission.INTERNET", PackageManager assigns a special GID to this application (based on the values in platform.xml file). During the launch of this application, a process of this app is setgid'ed with the value. Thus, the process of application obtains a right to create sockets.

参见http://stackoverflow.com/questions/20979478/how-uid-of-an-app-determined-during-install-in-android 
 
## 三 权限映射到UID, GROUPID和Capability机制

如前所述，每个程序在安装时都有建立一个系统ID，如app_15，用以保护数据不被其它应用获取。Android根据不同的用户和组，分配不同权限，比如访问SD卡，访问网络等等。底层映射为Linux权限。

1 应用申请权限

 1) 应用开发者通过AndroidManifest.xml中指定对应权限，再映射到底层的用户和组，默认情况下不设定特殊的权限。AndroidManifest加入权限后系统安装程序时会在图形界面中提示权限

 2) 如果是缺少某个权限（程序中使用的某种权限而在AndroidManifest.xml中并未声名），程序运行时会在logcat中打印出错误信息requires \\\<permission>

 3) 与某个进程使用相同的用户ID

  应用程序可与系统中已存在的用户使用同一权限，需要在AndroidManifest.xml中设置sharedUserId，如

    android:sharedUserId="android.uid.shared"

  作用是获得系统权限，但是这样的程序属性只能在build整个系统时放进去（就是系统软件）才起作用，共享ID的程序必须是同一签名的

 4)关于应用程序共用权限的问题，在PackageManagerService.java中有相关的配置

    PackageManagerService(){

        mSettings.addSharedUserLPw("android.uid.system",

            Process.SYSTEM_UID, ApplicationInfo.FLAG_SYSTEM);

        mSettings.addSharedUserLPw("android.uid.phone", RADIO_UID, ApplicationInfo.FLAG_SYSTEM,

            new int[] {UID_NET_RAW, UID_QCOM_DIAG, UID_NET_ADMIN});

        ……

    }

  比如：看到PhoneApp 的AndroidManifest.xml中android:sharedUserId="android.uid.phone" 使PhoneApp具有radio权限在访问RIL时会进行此权限检测

2 Android权限的实现

 1) 第一层：由应用设置，修改AndroidManifest.xml，形如：

    <uses-permission android:name=”android.permission.INTERNET”/>

 2) 第二层：框架层，权限对应组，frameworks/base/data/etc/platform.xml，形如：

    <permission name=”android.permission.INTERNET”>

      <group gid=inet” />

    </permission>

 3) 第三层：系统层，系统的权限，system/core/include/private/android_filesystem_config.h,形如：

　　　　#define AID_RADIO 1001 /* telephony subsystem, RIL */

　　　　#define AID_INET 3003 //建立SOCKET的权限

　　　　……

　　　　static const struct android_id_info android_ids[] = {

　　　　　　{ "radio", AID_RADIO, },

　　　　　　{ “inet”, AID_INET, },

3 系统权限

 1) 特殊权限的用户

　　#define AID_ROOT 0 /* traditional unix root user */

　　#define AID_SYSTEM 1000 /* system server */

　　#define AID_RADIO 1001 /* telephony subsystem, RIL */

　　#define AID_BLUETOOTH 1002 /* bluetooth subsystem */

　　#define AID_GRAPHICS 1003 /* graphics devices */

　　#define AID_INPUT 1004 /* input devices */

　　#define AID_AUDIO 1005 /* audio devices */

　　#define AID_CAMERA 1006 /* camera devices */

　　#define AID_LOG 1007 /* log devices */

 2) 查看系统的权限

	$ adb shell

	#pm list permissions

4 framework层对权限的判断

 1) 相关源码实现

    frameworks/base/services/java/com/android/server/PackageManagerService.java

    frameworks/base/services/java/com/android/server/am/ActivityManagerService.java

 2) 在系统层，如何查看某个应用的权限

  a) 在应用进程开启时，ActivityManagerService.java会在logcat中输出该应用的权限，形如：

    I/ActivityManager(1730): Start proc com.anbdroid.phone for restart com.android.phone:pid=2605 uid=1000 gids={3002,3001,3003}

 即它有3001,3002,3003三个权限：访问蓝牙和建立socket

  b) 注意：此打印输出在应用第一次启动时。如果进程已存在，需要先把对应进程杀掉，以保证该进程重新启动，才能显示

  c) 具体实现，见：
 framewors/base/services/java/com/android/server/am/ActivityManagerService.java的函数startProcessLocked()，其中取其组信息的具本语句是

    mContext.getPackageManager().getPackageGids(app.info.packageName);

## 四 runtime permission

Granting runtime permission on marshmallow for system app:

1. DefaultPermissionGrantPolicy. PackageManagerService.systemReady checks if this user's default runtime permissions are not set yet(i.e. this is a new user), if so, PackageManagerService calls DefaultPermissionGrantPolicy.grantDefaultPermissions() to check/grant permissions:

        public void grantDefaultPermissions(int userId) {
            grantPermissionsToSysComponentsAndPrivApps(userId);
            grantDefaultSystemHandlerPermissions(userId);
        }

There are two cases that your built-in app may be automatically granted with runtime permission.

A> grantPermissionsToSysComponentsAndPrivApps -> will grant runtime permission with FLAG_PERMISSION_SYSTEM_FIXED and FLAG_PERMISSION_GRANTED_BY_DEFAULT.

if your system app has uid<10000, you will be granted with permissions for your user group.

if your system app fits all below conditions, it will be granted the permissions.

    is a privilegedApp (under /system/priv-app/)

    is persistent (android:persistent="true")

    signed with platform signature.

B> grantDefaultSystemHandlerPermissions -> will grant runtime permission with FLAG_PERMISSION_GRANTED_BY_DEFAULT .

If your app is considered as a "default platform handler app", (i.e. your app is "expected to work out-of-the-box", like camera, dialer, SMS, calendar .etc, you can read more in method grantDefaultSystemHandlerPermissions()).

Other than that, your system application needs to ask user for granting dangerous permission, as long as it has targetSdk set to 23.

2. storage path
/data/system/users/0/runtime-permissions.xml