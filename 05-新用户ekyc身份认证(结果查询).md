# 新用户ekyc身份认证(结果查询)

请求地址：/polyConfig/polyMuserFaceVertify/checkResultWithOptionsRegister

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="118.30078125"></th><th width="126.234375"></th><th width="74.8828125"></th><th width="89.9609375"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>tradeMonth</td><td>流水分表月份</td><td>必填</td><td>N</td><td>10</td></tr><tr><td>bizFlowNo</td><td>流水号</td><td>必填</td><td>C(16,32)</td><td> </td></tr></tbody></table>

**响应报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="114.12109375"></th><th width="127.515625"></th><th width="58.41796875"></th><th width="103.28515625"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>authStatus</td><td>认证状态</td><td>必填</td><td>N</td><td>10待认证、20认证中、100认证通过、-100认证不通过</td></tr><tr><td>authMsg</td><td>认证描述</td><td>必填</td><td>C(2,256)</td><td>认证结果描述，失败时显示失败原因</td></tr></tbody></table>
