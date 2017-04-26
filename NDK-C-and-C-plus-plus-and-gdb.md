# eclipse集成开发环境
1.  安装插件CDT。在eclipse Help菜单下install New Software安装
2.  配置C/C++ builders， 具体project的property菜单下选择Builders，new一个Program的configure，main location指向NDK的ndk-build，可选择其他build-options中选项。将新configure排列第一行。（现在可以由ndk编译新工程）
3.  配置c/c++ General中的paths and Symbols，在includes第一行中增加ndk的各个头文件路径，比如$NDK/platforms/android-21/arch-arm/usr/include。（现在eclipse就不会报错了）

# 项目配置文件
ndk-build必须的工程文件：jni/Android.mk

## 1. Android.mk文件内容

* 生成可执行文件：

``LOCAL_CFLAGS += -pie -fPIE``

``LOCAL_LDFLAGS += -pie -fPIE``

``include $(BUILD_EXECUTABLE)``

* android log输出：

``LOCAL_LDLIBS    := -llog``
* 支持异常（依赖gnustl_static）：

``LOCAL_CPPFLAGS += -fexceptions``
* 支持RTTI（依赖gnustl_static）：

``LOCAL_CPPFLAGS += -frtti``

## 2. jni/Application.mk文件内容(可选)

* android NDK支持C++ 11：

``NDK_TOOLCHAIN_VERSION=4.8``

``APP_CPPFLAGS := -std=c++11``

* C++库选项（默认是最小的C++库）：

``APP_STL := stlport_static`` （标准库）

``APP_STL := gnustl_static`` （支持C++异常处理和RTTI）
* 强制重新编译 STLPort

``STLPORT_FORCE_REBUILD := true``
* 指定编译版本：

``APP_PLATFORM := android-21``
``APP_ABI := arm x86``

GDB远程调试：

    1 $ adb shell
    2 # ps   #查看要调试进程的PID
    3 # gdbserver :1234 --attach 96   #:1234是端口号，96 是进程ID
    4 $ adb forward tcp:1234 tcp:1234   #端口映射，将pc机的1234端口映射到手机的1234端口
    5 $ arm-eabi-gdb
    6 <gdb> target remote :1234   #连接本地的:1234端口，此端口已经和手机的1234端口做好映射。
    7 <gdb> file xxx/out/target/xx...xx/symbols/system/bin/mediaserver
        #加载可执行程序，注意选择symbols下的，如果调试的进程是app进程，
    这里选择app_process。
    8 <gdb> set solib-search-path xxx/out/target/xx...xx/symbols/system/lib
        #加载所有的动态连接库，注意选择symbols下的。
    9 <gdb> bt   #查看调用堆栈
    10 <gdb> list xxx/xxx..xxx/xxx.cpp   #查看相关文件
    11 <gdb> b 100    #在文件的第100行打断点
    12 <gdb> c    #继续执行程序