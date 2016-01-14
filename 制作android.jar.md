1. 解压原有的android.jar
unzip -d android-sdk android.jar
2. 往解压后的目录中添加自己的文件，
比如copy -r out/target/common/obj/JAVA_LIBRARIES/framework_intermediates/classes/* android-sdk
3. 重新打包
jar cfM android.jar *

framework.jar也可以直接用，但是必须转换一下：
d2j-dex2jar.sh framework.jar -o framework-jar.jar