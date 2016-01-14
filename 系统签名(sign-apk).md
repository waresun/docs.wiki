1.需要platform.pk8 platform.x509.pem，可以在源码目录build\target\product\security中找到

2 生成shared.priv.pem
openssl pkcs8 -in platform.pk8 -inform DER -outform PEM -out shared.priv.pem -nocrypt

3 生成pkcs12，(输入密码默认是android，如是自己制作的key，输入对应的密码)
openssl pkcs12 -export -in platform.x509.pem -inkey shared.priv.pem -out shared.pk12 -name androiddebugkey

4 生成debug.keystore
keytool -importkeystore -deststorepass android -destkeypass android -destkeystore debug.keystore -srckeystore shared.pk12 -srcstoretype PKCS12 -srcstorepass android -alias androiddebugkey

5.导入eclipse or IntelliJ
也可以直接签名：
java -jar out/host/linux-x86/framework/signapk.jar platform.x509.pem platform.pk8 XXXX.apk XXXX-signed.apk