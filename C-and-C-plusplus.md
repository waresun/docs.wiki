### C＆C＋＋的标准库
C标准库有十五个头文件:assert.h ctype.h error.h float.h limits.h locate.h math.h setjmp.h signal.h stdarg.h stddef.h stdio.h stdlib.h string.h time.h

C++标准库的内容总共在50个标准头文件中定义，其中18个提供了C库的功能.

C语言中的库的头文件可以直接应用于C++的源程序中（如使用``#include<math.h>``）；然而C++11标准使用新的方法，即``#include<cmath>``，就是“加头去尾”。
### C++与C混合编程
使用编译宏：

``#ifdef __cplusplus``

``extern "C" {``

``　#endif``

``　#ifdef __cplusplus``

``}``

``#endif``

C不支持"C"关键字，所以需要包一个_cplusplus宏。C++为了支持函数重载，编译后的符号名由函数名+参数类型们构成（不同与C仅有函数名），_func-name_type1_type2 vs. _func-name。因此需要用“C“关键字告诉C++编译器，不要按照重载函数方式去编译函数。
# eclipse集成开发环境
1.  安装插件CDT。在eclipse Help菜单下install New Software安装
2.  如果要很好地支持C++11, 则升级GCC & G++到4.7以上 （比如std::begin, std::end）
3.  修改c++ project include