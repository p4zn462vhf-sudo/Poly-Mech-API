# USDT地址详情解密

请求地址：/polyConfig/polyUserAddress/findDetail

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="113.53515625"></th><th width="110.51953125"></th><th width="66.265625"></th><th width="78.8359375"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>workId</td><td>唯一id</td><td>必填</td><td>C (32)</td><td></td></tr></tbody></table>

**响应报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="137.36328125"></th><th width="123.7578125"></th><th width="69.015625"></th><th width="100.29296875"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>workId</td><td>唯一id</td><td>必填</td><td>C (32)</td><td></td></tr><tr><td>userUid</td><td>用户uid</td><td>必填</td><td>N(7,9)</td><td>6522354</td></tr><tr><td>userName</td><td>用户名</td><td>必填</td><td>C(2,32)</td><td>我是用户</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C(2,32)</td><td>A89948NG</td></tr><tr><td>currency</td><td>币种</td><td>必填</td><td>C(2,16)</td><td>USDT</td></tr><tr><td>publicProtocol</td><td>公链协议</td><td>必填</td><td>C(2,16)</td><td>TRC20</td></tr><tr><td>address</td><td>地址信息</td><td>必填</td><td>C(10,100)</td><td>解密后明文625C2DD88023DA65AC9991E0594ABE31AA1528A2</td></tr><tr><td>addressLast</td><td>地址后四位</td><td>必填</td><td>C(4)</td><td>ewgf</td></tr><tr><td>drawNum</td><td>提币次数</td><td>可空</td><td>N(1,4)</td><td>3</td></tr><tr><td>totalAmt</td><td>累计提币量</td><td>可空</td><td>N(1,20)</td><td>11.666661</td></tr><tr><td>status</td><td>状态</td><td>必填</td><td>N(2,4)</td><td>100启用、-100停用</td></tr><tr><td>reviewStatus</td><td>审核状态</td><td>必填</td><td>N(2,4)</td><td>10待审 100通过 -100驳回</td></tr></tbody></table>
