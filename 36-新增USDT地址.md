# 新增USDT地址

每条公链协议绑定一个地址，如需更换需要先删除后重新新增

请求地址：/polyConfig/polyUserAddress/add

**请求报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="137.00390625"></th><th width="95.82421875"></th><th width="66.05078125"></th><th width="96.65625"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>currency</td><td>币种</td><td>必填</td><td>C(2,16)</td><td>USDT</td></tr><tr><td>publicProtocol</td><td>公链协议</td><td>必填</td><td>C(2,16)</td><td>TRC20</td></tr><tr><td>address</td><td>地址信息</td><td>必填</td><td>C(10,100)</td><td>明文地址</td></tr><tr><td>payPwd</td><td>支付密码</td><td>必填</td><td>C32)</td><td>32位md5后的值，全小写</td></tr><tr><td>smsCode</td><td>验证码</td><td>必填</td><td>C(6)</td><td>456123</td></tr><tr><td>tradeMonth</td><td>活体认证返回的月份</td><td>必填</td><td>N(1,2)</td><td>例如5</td></tr><tr><td>bizFlowNo</td><td>活体认证返回的流水号</td><td>必填</td><td>C(16,32)</td><td>2812837913829313988</td></tr></tbody></table>

**响应报文(业务参数定义)**

**无**
