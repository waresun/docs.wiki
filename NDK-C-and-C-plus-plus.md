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
