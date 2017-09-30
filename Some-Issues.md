1.您好，我想知道，有没有办法通过spice-web-client将SPICE密码传递给websockify代理？
谢谢。
我设法用一个小补丁解决我的问题：
https://github.com/Seitanas/kvm-vdi/commit/15f63a33fbfac63cde43905cfbb3623ca96e93ee.patch
现在您可以使用以下URL访问虚拟机：
YOURHOST / eyeos-web-client /？host = WEBSOCKIFY_PORT＆port = WEBSOCKIFY_PORT？password = SPICE_PASSWORD＆vmInfoToken = TOKEN_NAME
------------------------------------------------------------------------------------
From 15f63a33fbfac63cde43905cfbb3623ca96e93ee Mon Sep 17 00:00:00 2001
From: seitanas <tadas@ring.lt>
Date: Mon, 8 Aug 2016 13:57:48 +0300
Subject: [PATCH] Fixing issues with SPICE password on eyeOS SPICE HTML5 client

---
 spice_html5/lib/utils.js | 2 +-
 spice_html5/run.js       | 2 +-
 2 files changed, 2 insertions(+), 2 deletions(-)

diff --git a/spice_html5/lib/utils.js b/spice_html5/lib/utils.js
index 1b7bda7..ad7e9b7 100644
--- a/spice_html5/lib/utils.js
+++ b/spice_html5/lib/utils.js
@@ -290,7 +290,7 @@ wdi.Utils = {
          * If not, an URL with destInfoToken is generated, host and port are resolved by backend service.
          */
         if ( ! destHost || ! destPort ) {
-            url = protocol + '://' + host + ':' + port + '/websockify/destInfoToken/' + destInfoToken + '/type/' + type;
+	    url = protocol + '://' + host + ':' + port + '&token='+destInfoToken;
         } else {
             url = protocol + '://' + host + ':' + port + '/websockify/host/' + destHost + '/port/' + destPort + '/type/' + type;
         }
diff --git a/spice_html5/run.js b/spice_html5/run.js
index e1e5a86..690926c 100644
--- a/spice_html5/run.js
+++ b/spice_html5/run.js
@@ -211,7 +211,7 @@ function start () {
 		'host': getURLParameter('host') || '10.11.12.100',
 		'port': getURLParameter('port') || 8000,
 		'protocol': getURLParameter('protocol') || 'ws',
-		'token': '1q2w3e4r',
+		'token': getURLParameter('password') || '',
 		'vmHost': getURLParameter('vmhost') || false,
 		'vmPort': getURLParameter('vmport') || false,
 		'useBus': false,
------------------------------------------------------------------------------------

2.在run.js中，有两个参数：token和vmInfoToken，该标记位于第214行，vmInfoToken位于第238行。令牌和vmInfoToken有什么区别？
另一个问题，websockify如何使用--target-config？
------------------------------------------------------------------------------------
3.嗨，嗨，
我有一个问题要使用这个软件：websockify设置作为token-plugin模式运行，我想让spice web客户端将一个虚拟机的令牌传递给websockify，那我该怎么办？
我看到run.js中有一个参数“vmInfoToken”，但是在调用url http：//localhost/spice-web-client/index.html？vmInfoToken = abc＆host = 192.168.10.100＆port = 5959时不起作用。
欢迎任何建议！
先谢谢，
克里斯
Re:
我得到了解决方案，修改lib / utils.js文件，293行更改为你想要的，我测试了它，它的作品！
------------------------------------------------------------------------------------
4.嗨家伙：
当我关闭香料网络客户端的网页时，但是子程序websockify并不总是退出。我跟踪香料网络客户端的代码。当子进程退出时，我发现子进程块“SimpleHTTPRequestHandler.handle”。我觉得香料网络客户端的websocket设置了问题。
Re:
使用最新版本的Chrome浏览器可以解决这个问题。
------------------------------------------------------------------------------------
5.大约60秒没有客户端输入后，连接终止（1006）。
如何调整这个时期？我想我看到它在文件的某个地方，现在找不到它... 
理想情况下，我将完全跳过自动超时。
谢谢。
Re：
我通过调整proxy_read_timeout和proxy_send_timeout我的nginx代理来摆脱它！
但是，然后我将操作系统从RHEL 6切换到Ubuntu Xenial，问题已经结束了。现在不是60年代，而是20-40分钟。我的客户端操作系统在一段时间后杀死空闲连接
eyeOS客户端内置有心跳机制吗？我可以看到类似的东西
'heartbeatToken': 'heartbeat',
'heartbeatTimeout': 4000,//miliseconds
在run.js。
任何人？输入高度赞赏。
------------------------------------------------------------------------------------
6.嗨，我已经成功地使用你的软件一段时间了，这是非常好的，谢谢你。这是一个很棒的项目。我遇到了一个我认为可能与软件相关的问题，因为我已经在3种不同的浏览器（chrome / canary，firefox和safari）中尝试过
我有我的图像连接到ldap进行身份验证，我可以通过virt-viewer进行登录，但是当尝试使用html5客户端登录该帐户时，我无法添加密码中的[']。它不会打入浏览器框。最初在得到auth拒绝的错误时，有一点测试证明键盘似乎只是忽略该按钮。
所有其他字符工作。在密码中没有该字符的其他帐户工作。
编辑：您可以点击屏幕上的键盘来绕过它。
谢谢。
Re:
这是因为默认布局run.js是西班牙语。更改为'layout': 'us'
------------------------------------------------------------------------------------
7.嗨，
我需要创建一个新的键盘映射（用于法语键盘）。
有人可以解释我应该把所有keymaps地图（在名为keymaps * .js的文件中）放在哪里？
特别是可以得到要发送的键码？例如：什么意思
charmapUS['~']   = [[0x2A, 0, 0, 0], [0x29, 0, 0, 0], [0xA9, 0, 0, 0], [0xAA, 0, 0, 0]];
？
欢迎任何建议:-)
感谢您的帮助，
弗雷德。
Re:
嗨，
我想我们已经弄清楚了：
4字节阵列中的每一个都代表了一个关键。
每个键都被描述为扫描码。您将在互联网上找到您的语言扫描码列表，例如https://msdn.microsoft.com/en-us/library/ms892155.aspx
我们来做一个例子：我们要写一个'a'，所以我们将搜索'a'的扫描码是“0x10”。
所以第一个数组将是：[0x10,0,0,0]。下一个数组是数学的一点点。如果按“a”键，则必须先释放它。这是第二个数组。您必须计算键+ 0x80的扫描码，因此对于'a'，它将为0x90（使用：http : //www.miniwebtool.com/hex-calculator/），数组将如下所示：
charmapFR [' a'] = [[0x10,0,0,0]，[0x90,0,0,0]]
知道它变得有点复杂：你想写'A'，所以你必须使用SHIFT-Key 
为了做到与以前一样的过程，但知道你有两个键在以下的seqeuence：
SHIFT - > a - > a-release - > SHIFT-Release，如果你构建它，它看起来像：
charmapFR ['A'] = [[0x2A，0,0,0]，[0x10,0,0,0]，[0x90,0 ，0,0]，[0xAA，0，0，0]] 
（我使用了德语SHIFT-Key-Scancode 0x2A，但应该与美国和法国相同）。
如果您必须按更多的键，因为两个只需按照正确的顺序向阵列添加更多的键。
一个特殊情况是在美国不可用的ALTGR-Key，所以你可以看一下
德国的键盘映射：741b8cf＃diff-f0c53991475e19ce034738c072f7688cR59
在这里，您必须使用以下数组按ALTGR组合键：
[[0xE0，0x38,0,0]，...，[0xE0，0xB8,0,0]];
我希望这对你和其他用户有帮助:)