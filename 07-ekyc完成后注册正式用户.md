# ekyc完成后注册正式用户

请求地址：/polyConfig/polyAppUserLogin/doUserRegisterSync

**请求报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="117.71484375"></th><th width="158.3203125"></th><th width="60.16015625"></th><th width="92.90625" valign="top"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td valign="top">类型</td><td>备注</td></tr><tr><td>merchUid</td><td>商户UID</td><td>必填</td><td valign="top">N</td><td>542343</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td valign="top">C(2,32)</td><td>A89948NG</td></tr><tr><td>mobileArea</td><td>区域编码</td><td>必填</td><td valign="top">C(2,6)</td><td>+86</td></tr><tr><td>mobile</td><td>手机号</td><td>必填</td><td valign="top">C (13,19)</td><td>+8613012345214</td></tr></tbody></table>

**响应报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="110.10546875"></th><th width="96.8671875"></th><th width="59.29296875"></th><th width="62.76953125" valign="top"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td valign="top">类型</td><td>备注</td></tr><tr><td>userUid</td><td>用户UID</td><td>必填</td><td valign="top">N</td><td>54234355用户唯一的uid后续都需要用，需保存</td></tr><tr><td>createTime</td><td>注册时间</td><td>必填</td><td valign="top">N</td><td>13位时间戳</td></tr></tbody></table>
