# 新用户ekyc身份认证(认证完成通知)

说明：客户端完成人脸验证后，需调用此接口通知，已完成刷脸，用来更新状态

请求地址：/polyConfig/polyMuserFaceVertify/doClientNotifyResultRegister

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="118.30078125"></th><th width="126.234375"></th><th width="74.8828125"></th><th width="89.9609375"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>tradeMonth</td><td>流水分表月份</td><td>必填</td><td>N</td><td>10</td></tr><tr><td>bizFlowNo</td><td>流水号</td><td>必填</td><td>C(16,32)</td><td> </td></tr></tbody></table>

**响应报文(业务参数定义)**

**无**
