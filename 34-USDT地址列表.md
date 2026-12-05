# USDT地址列表

请求地址：/polyConfig/polyUserAddress/findList

**请求报文(业务参数定义)**

<table data-header-hidden><thead><tr><th width="102.0703125"></th><th width="113.27734375"></th><th width="74.51953125"></th><th width="68.5078125"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>userUid</td><td>用户UID</td><td>必填</td><td>N</td><td>54234355用户唯一的uid</td></tr></tbody></table>

**响应报文(业务参数定义)**

<table data-header-hidden data-search="false"><thead><tr><th width="135.76953125"></th><th width="107.05078125"></th><th width="69.875"></th><th width="101.9609375"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>workId</td><td>唯一id</td><td>必填</td><td>C (32)</td><td></td></tr><tr><td>userUid</td><td>用户uid</td><td>必填</td><td>N</td><td>6522354</td></tr><tr><td>userName</td><td>用户名</td><td>必填</td><td>C(2,32)</td><td>我是用户</td></tr><tr><td>userNo</td><td>用户编号</td><td>必填</td><td>C(2,32)</td><td>A89948NG</td></tr><tr><td>currency</td><td>币种</td><td>必填</td><td>C(2,16)</td><td>USDT</td></tr><tr><td>publicProtocol</td><td>公链协议</td><td>必填</td><td>C(2,16)</td><td>TRC20</td></tr><tr><td>address</td><td>地址信息</td><td>必填</td><td>C(10,200)</td><td>加密密文625C2DD88023DA65AC9991E0594ABE31AA1528A288A205A28DD303D7128EE5B80498945965A2C8725A7FD6BA33041347</td></tr><tr><td>addressLast</td><td>地址后四位</td><td>必填</td><td>C(4)</td><td>ewgf</td></tr><tr><td>drawNum</td><td>提币次数</td><td>可空</td><td>N</td><td>3</td></tr><tr><td>totalAmt</td><td>累计提币量</td><td>可空</td><td>N</td><td>11.666661</td></tr><tr><td>status</td><td>状态</td><td>必填</td><td>N</td><td>100启用、-100停用</td></tr><tr><td>reviewStatus</td><td>审核状态</td><td>必填</td><td>N</td><td>10待审 100通过 -100驳回</td></tr></tbody></table>
