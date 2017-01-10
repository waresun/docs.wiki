1. android have two security mechanisms, one at the system level and the other at the ICC level.

2. System level protection is same as lunux. use User IDs and File Access to control.

  2.1 每个应用程序必须签名。签名决定签名级别权限和共享UID。使用共享UID可以：

    1，在Manifest节点中增加android:sharedUserId属性， 

    2，在Android.mk中增加LOCAL_CERTIFICATE制定前面（build/target/product/security目录中有四组默认签名：testkey,platform,shared,media）， 

    3，把APK的源码放到packages/apps/目录下，用mm进行编译。eclipse编译不需要2-3步骤。

  2.2 在安装的时候，Android会给每个程序分配一个不同的Linux用户身份(UID)。uid, gid的分配也涉及到permissions,参见《ui, groupid and permissions》章节。

3. ICC level protection是源自/dev/binder必须任何进程可读写，安全前者cover不到，依赖permission机制。permission就是个label。

  3.1 系统permission定义在Manifest.permission类中，自定义权限在AndroidManifest.xml中使用permission标签声明。

  3.2 应用在AndroidManifest.xml里申请需要的权限。为组件设定权限

  3.3 安装时自定义权限进入package的permissions这个list结构中和全局的mSettings.mPermissions。申请的权限进入package的grantedPermissions。设定的权限进入aInfo.permission

  3.4 packageManager service数据结构mSettings.mUserIds维护uid和packageSetting的索引

  3.5 处理intent时ActivityManager会找aInfo.permission，packageManager service会从mUserIds找到uid的package里grantedPermissions（mSettings.getUserIdLP(uid);)，没有去系统mSystemPermissions找(mSystemPermissions.get(uid);)

  3.6 permission检查通过则允许调用。

  3.1-3.6构成MAC

4.permissions使用流程

     4.1 exported attribute to make components be public vs. private

     4.2 android:permission in activity, service, receiver. android:readPermission and android:writePermission in ContentProvider.

     4.3 broadcast intent permissions, sendBroadcast(intent, "perm.xxxx")

    4.4 Other Permission Enforcement, Context.checkCallingPermission()in service, Context.checkPermission etc

    4.5 URI Permissions:Intent.FLAG_GRANT_READ_URI_PERMISSION along with android:grantUriPermissions或者grant-uri-permissions标签

5.权限授权相关

    5.1 Permission的保护等级决定授权结果。permission的保护等级通过protectionLevel属性设置, 共有4种: normal,dangerous,signature,signatureOrSystem. 除了dangerous当sdk>23且targetSDK>23时是动态授权，其他都是安装时授权。
    5.2 针对动态授权， 系统新增了API。

        ContextCompat.checkSelfPermission
        ActivityCompat.shouldShowRequestPermissionRationale
        ActivityCompat.requestPermissions
        FragmentCompat.requestPermissions
        onRequestPermissionsResult

6.另一个易混淆的概念：AppOps

    6.1 后引入的AppOps不是对”权限“的管理，而是对”动作“的管理。permissions和Operations平行。AppOps也许会读取权限授权信息去授权应用某些动作。

    6.2 AppOps将管理数据保存在静态文件/data/system/appops.xml中，Operations的定义码位于AppOpsManager.java

    6.3 结构图如下
![AppOps](https://github.com/waresun/docs/blob/master/1469773206868.png)


