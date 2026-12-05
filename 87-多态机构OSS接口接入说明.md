# 多态机构OSS接口接入说明

### 1、 接入说明

&#x20;

#### 接口接入技术 <a href="#jie-kou-jie-ru-ji-shu" id="jie-kou-jie-ru-ji-shu"></a>

接口接入技术使用标准的https协议（单校验）通讯和具有<a href="http://baike.baidu.com/view/421194.htm" target="_blank">安全性</a>的<a href="http://baike.baidu.com/view/16147.htm" target="_blank">ssl</a>加密传输，建立<a href="http://baike.baidu.com/view/17249.htm" target="_blank">信息安全</a>通道，来保证数据传输的安全。业务数据按照接入规范中定义的格式进行传输，编码格式为UTF-8，请重点关注接入规范部分的JSON报文格式说明。

&#x20;

#### 关于签名、加密

此接口无需加签、加密；

&#x20;

已登录接口：

请求报文：

{"data":"{\\"fileName\\":\\"32428040243.jpg\\",\\"fileSize\\":\\"623434\\"}","loginToken":"100951470JDCJGR8NSPM4YQFWN0DRSI822787","userIp":"12.32.4.65","polyOrgUid":82278,"reqTime":"2026-11-17 16:19:37","deviceId":"C3G6FQVZF5KMVPJKSOQLAL1KS8GVUTFI","reqSn":"7428540554024415"}

&#x20;

返回报文：

{"data":"{\\"url\\":\\"/2026/09123133/32428040243.jpg\\",\\"fileSize\\":\\"623434\\"}","loginToken":"100951470JDCJGR8NSPM4YQFWN0DRSI822787","polyOrgUid":82278,"reqSn":"7428540554024415","respTime":"2026-11-17 16:19:39","retCode":"000000","retMsg":"成功"}

&#x20;

### 2、接入规范

#### 请求地址

请求地址：访问域名+业务接口的接口路径

如登录接口：

<http://127.0.0.1:8080/poly-gateway>/polyParam/oss/create\_100

#### 公共参数

请求参数：

<table data-header-hidden data-search="false"><thead><tr><th width="142.2265625"></th><th width="147.1328125"></th><th width="58.92578125"></th><th width="100.61328125"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>polyOrgUid</td><td>多态机构uid</td><td>必填</td><td>N(5)</td><td>固定UID，提前分配给对方</td></tr><tr><td>reqSn</td><td>请求序号</td><td>必填</td><td>C(10,32)</td><td>请求唯一编号全局唯一</td></tr><tr><td>reqTime</td><td>请求时间</td><td>必填</td><td>C(19)</td><td>yyyy-MM-dd HH:mm:ss</td></tr><tr><td>deviceId</td><td>设备唯一ID</td><td>必填</td><td>C(16,64)</td><td>27959e8f-1356-5b44-a7d2-b9a00bd94ab2</td></tr><tr><td>userIp</td><td>用户客户端的ip</td><td>必填</td><td>C(8,100)</td><td>用户ip，切记是客户端的ip</td></tr><tr><td>loginToken</td><td>当前登录token</td><td>必填</td><td>C(28,40)</td><td> </td></tr><tr><td>data</td><td>请求参数内容</td><td>必填</td><td>C</td><td>参考业务接口</td></tr></tbody></table>

返回参数：

<table data-header-hidden data-search="false"><thead><tr><th width="156.30859375"></th><th width="143.96484375"></th><th width="68.91796875"></th><th width="93.9765625"></th><th></th></tr></thead><tbody><tr><td>节点名</td><td>字段名称</td><td>可空</td><td>类型</td><td>备注</td></tr><tr><td>polyOrgUid</td><td>多态机构uid</td><td>必填</td><td>N(5)</td><td>固定UID，提前分配给对方</td></tr><tr><td>reqSn</td><td>请求序号</td><td>必填</td><td>C(10,32)</td><td>请求唯一编号全局唯一</td></tr><tr><td>respTime</td><td>返回时间</td><td>必填</td><td>C(19)</td><td>yyyy-MM-dd HH:mm:ss</td></tr><tr><td>loginToken</td><td>当前登录token</td><td>必填</td><td>C(28,40)</td><td> </td></tr><tr><td>retCode</td><td>返回码</td><td>必填</td><td>C(6)</td><td>000000为成功，其他为失败</td></tr><tr><td>retMsg</td><td>返回描述</td><td>必填</td><td>C(2,64)</td><td> </td></tr><tr><td>data</td><td>返回参数内容</td><td>必填</td><td>C</td><td>参考业务接口</td></tr></tbody></table>

&#x20;
