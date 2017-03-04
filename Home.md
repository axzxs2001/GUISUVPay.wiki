Welcome to the GUISUVPay wiki!
##GUISUVPay分为三个项目：
* AopSdk为支付宝的源码
* GUISUVEntity为GUISUVPay使用的实体类项目
* GUISUVPay为真正的支付项目

##GUISUVPay项目说明
1. 支付宝的扫码支付，条码支付全部在AlipayMDMController中实现
2. 微信的扫码支付，刷卡支付分别在WXSMController和WXSKController中实现
3. Aplipay中存放支付宝的证书
4. cert中存放微信的证书（记得要在测试的电脑上安装此证书哦）
5. 本项目使用的日志是NLog，默认会写在C:\Temp下，可以通过修改NLog.config来修改日志路径和方式（如想把日志写到数据库）
6. 本项目引入了swagger来作为测试的文档工具，方便对接方使用和测试

##GUISUVPay APIs如下图：
![Alt text](http://www.dlsaiko.net/GUISUVPayActions.png "GUISUVPay API")