# 短信发送(注册)

请求地址：/polyParam/polySmsSend/sendMsgCodeByMobile\_2090

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="111.81640625"></th><th width="93.94140625"></th><th width="57.4296875"></th><th width="88.203125"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>mobileArea</td><td>区域编码</td><td>必填</td><td>C(2,6)</td><td>+86</td></tr><tr><td>mobile</td><td>手机号</td><td>必填</td><td>C (13,19)</td><td>+8613012345676</td></tr></tbody></table>

**响应报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="117.82421875"></th><th width="92.6953125"></th><th width="63.44921875"></th><th width="87.3671875"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C(2,32)</td><td>20261102254736</td></tr><tr><td>merchUid</td><td>商户uid</td><td>必填</td><td>N(5)</td><td>58422</td></tr><tr><td>merchName</td><td>商户名</td><td>必填</td><td>C(2,32)</td><td>我是商户</td></tr></tbody></table>
