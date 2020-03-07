个人搭建SSR服务端

购买官方的vps服务器自己搭建SSR服务端，这里以搬瓦工为例SSR的搭建步骤：
1. 购买1台国外VPS服务器。
2. 在服务器上安装SSR服务端。
3. 在本地电脑或手机等设备上，安装SSR客户端并与服务端连接，OK。
下面我们会分步详细介绍，按照下面的步骤，看完你就能享受自己的SSR科学冲浪啦！ 
![](https://github.com/alanhuang1987/-SSR/blob/master/an1.png?raw=true)
1. 进入官网后：https://bwh88.net ，会出现下图界面。选择你一个套餐
![](https://github.com/alanhuang1987/-SSR/blob/master/da1.jpg?raw=true)

2. 在下图界面中，Promotional Code处，输入优惠码，然后点击右边的 Validate Code使优惠码生效。看到价格成功降低后，点击最下方的Checkout进入下一界面。

![](https://github.com/alanhuang1987/-SSR/blob/master/da2.jpg?raw=true)

3. 进入下图界面后，如果你没有账号，那么会要求填写注册信息，按下图提示进行填写。其中国家一项一定要与实际保持一致，其它可以随意一些，不必完全真实。信息填写完成后，下方的支付方式选择Alipay即为支付宝，点击最下方按钮就会跳转到支付宝付款界面，支付宝会自动将美元折合成人民币付款，其它与我们日常使用支付宝是一样的。
![](https://github.com/alanhuang1987/-SSR/blob/master/da3.jpg?raw=true)

4. 支付成功后，进入邮箱收取服务器root密码

![](https://github.com/alanhuang1987/-SSR/blob/master/da4.jpg?raw=true)

5. 使用Winscp和Putty，登录VPS服务器开搞吧。Winscp和Putty用法


提示：如果付款阶段因故未能付款成功，那么此时的搬瓦工账号，其实已经注册成功了，订单也已经生成。可以登录搬瓦工后台，依次点击菜单中的Billing——My Invoices，进去后就可以找到未付款订单，可以重新付款。


搬瓦工后台面板简介
1.首先点击进入搬瓦工官网首页，点击页面右上角的Client Area 登录进入后台管理界面。2.点击Services——My Services——KiwiVM Control Panel，进入后台控制面板。
![](https://github.com/alanhuang1987/-SSR/blob/master/da5.jpg?raw=true)

3.下图即为换瓦工后台控制面板，常用操作已用红字标识。开机、关机、重启root密码、换系统、换机房、换IP、Shadowsocks一键安装、ShadowsocksR一键安装等操作，都可以在这里自主实现。具体流程中会有相关提示，按提示操作很简单。
![](https://github.com/alanhuang1987/-SSR/blob/master/da6.jpg?raw=true)

SSR服务端搭建安装。
服务器系统：CentOS 6 及以上、Debian 7 及以上、Ubuntu 12 及以上系统内存支持128M及以上，推荐256M起步。

搭建SSR服务端流程
1. 在电脑端打开Putty，连接VPS服务器，以root用户登录。

2. 登录成功后，依次运行以下三条命令：

wget	--no-check-certificate	-O	shadowsocks-all.sh https://raw.githubusercontent.com/teddysun/shadowsocks_install/master/shadows ocks-all.sh


chmod +x shadowsocks-all.sh


./shadowsocks-all.sh 2>&1 | tee shadowsocks-all.log


提示： 如果运行上面第一条命令时， 出现找不到wget之类的提示， 则表明系统没有预装wget，先运行以下命令完成wget的安装

CentOS：

yum -y install wget Ubuntu/Debian：

apt-get -y install wget

 

3. 接下来会有几个参数需要选择，依次为：

![](https://github.com/alanhuang1987/-SSR/blob/master/da7.jpg?raw=true)


9. 经过以上几个简单的参数选择后， SSR服务器端已经自动安装成功了。保险起见， 输入reboot重启VPS服务器，SSR会自动随系统重启。

10. 接下来就可以根据不同的设备（PC,安卓，ios）安装SSR客户端，输入相应的参数（ip,端口，密码），就可以开始科学冲浪了。如何安装下面文章有教程。
