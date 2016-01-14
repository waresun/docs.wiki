1. 解压原有的android.jar
2. 往解压后的目录中添加自己的文件，比如copy -r out/target/common/obj/JAVA_LIBRARIES/framework_intermediates/classes/* .
3. 重新打包
jar cfM android.jar *