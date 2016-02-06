# eclipse集成开发环境
1.  安装插件CDT。在eclipse Help菜单下install New Software安装
2.  配置C/C++ builders， 具体project的property菜单下选择Builders，new一个Program的configure，main location指向NDK的ndk-build，可选择其他build-options中选项。将新configure排列第一行。（现在可以由ndk编译新工程）
3.  配置c/c++ General中的paths and Symbols，在includes第一行中增加ndk的各个头文件路径，比如$NDK/platforms/android-21/arch-arm/usr/include。（现在eclipse就不会报错了）