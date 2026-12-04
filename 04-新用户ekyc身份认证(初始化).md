# 新用户ekyc身份认证(初始化)

请求地址：/polyConfig/polyMuserFaceVertify/initializeWithOptionsRegister

官方参考资料：<https://www.alibabacloud.com/help/zh/ekyc/latest/pnklrdbny4tg6c1m-1?spm=a2c63.p38356.help-menu-445633.d_2_9_0_0_2_0_0_0.6a15c9ccVg5uK2>

**请求报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="118.45703125"></th><th width="139.38671875"></th><th width="58.015625"></th><th width="98.734375"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C(2,32)</td><td>20261102254736</td></tr><tr><td>userName</td><td>用户姓名</td><td>必填</td><td>C(2,32)</td><td>张三</td></tr><tr><td>merchUid</td><td>商户uid</td><td>必填</td><td>N</td><td>58422</td></tr><tr><td>merchName</td><td>商户名</td><td>必填</td><td>C(2,32)</td><td>我是商户</td></tr><tr><td>metaInfo</td><td><p>客户端环境信息</p><p>(阿里接口需要)</p></td><td>必填</td><td>C(16,256)</td><td><p>{</p><p>  "zimVer": "3.0.0",</p><p>  "appVersion": "1",</p><p>  "bioMetaInfo": "4.1.0:1150****,0",</p><p>  "appName": "com.aliyun.antcloudauth",</p><p>  "deviceType": "h5",</p><p>  "osVersion": "iOS 10.3.2",</p><p>  "apdidToken": "",</p><p>  "deviceModel": "iPhone9,1"</p><p>}</p></td></tr><tr><td>idCard</td><td>身份证号</td><td>必填</td><td>C(16,19)</td><td> </td></tr></tbody></table>

**响应报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="124.859375"></th><th width="124.54296875"></th><th width="58.5390625"></th><th width="90.67578125"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>tradeMonth</td><td>流水分表月份</td><td>必填</td><td>N</td><td>需要保存后续需要</td></tr><tr><td>bizFlowNo</td><td>流水号</td><td>必填</td><td>C(16,32)</td><td>需要保存后续需要</td></tr><tr><td>transactionId</td><td>认证流程的唯一标识</td><td>必填</td><td>C(16,64)</td><td>并用于发起CheckResult接口请求</td></tr><tr><td>protocol</td><td>认证标准加密协议</td><td>必填</td><td>C(16,64)</td><td>建议获取该参数并传递给客户端 SDK。客户端 SDK 将基于此参数减少网络交互，并支持动态网络切换，以提升用户体验。</td></tr></tbody></table>
