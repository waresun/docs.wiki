# RILD
* 入口在init.xxx.rc
* android实现在hardware/ril/rild，但是具体实现由厂家的rild完成。
* 高通实现在vendor/qcom/proprietary/qcril。rild通过环境变量rild.libpath加载qcril。
* rild和qcril的接口如下：

`static struct RIL_Env s_rilEnv = {`
    `RIL_onRequestComplete,`
    `RIL_onUnsolicitedResponse,`
    `RIL_requestTimedCallback`
`};`

`typedef struct {`
    `int version;        /* set to RIL_VERSION */`
    `RIL_RequestFunc onRequest;`
    `RIL_RadioStateRequest onStateRequest;`
    `RIL_Supports supports;`
    `RIL_Cancel onCancel;`
    `RIL_GetVersion getVersion;`
`} RIL_RadioFunctions;`

# Framework层
* RILJ和IMS位于frameworks/opt/telephony
* 高通的ims位于vendor/qcom/proprietary/telephony-apps/ims
* ims的ImsSenderRxr.java类似RILJ和rild通信

`#define QCRIL_QMI_IMS_SOCKET_PATH "/dev/socket/qmux_radio/rild_ims"` //@rild

# PhoneApp
* 位于packages/services/Telephony

# 附图

![rild arch](https://github.com/waresun/docs/blob/master/rild.gif)
