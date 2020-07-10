# 介绍
这个主页由一群发烧友进行维护，他们不断改进维护 Proxmark3 的功能, 最初由 Jonathan Westhues 进行开发并在GPL协议下进行发布。我们建议您访问他的[网站](http://cq.cx/proxmark3.pl)，阅读关于他构建 proxmark3 的原始文章，并了解从基本的 [prox](http://cq.cx/prox.pl) 到 [markII](http://cq.cx/proxmarkii.pl) ，到最终 [proxmark3](http://cq.cx/proxmark3.pl) 的历史进程。特别提示：在 Jonathan 网站上的有关于这个开发板的部分文章可能已经过时了, 一些最新的功能继续由爱好者进行开发, 例如，[Gerhard de Koning Gans](http://gerhard.dekoninggans.nl/proxmark/software) 添加了对ISO-14443a的支持，还有许多其他的爱好者利用自己的时间对Proxmark3 进行新的功能开发。

为了进一步帮助 Proxmark3 的初学者，我们在此 Wiki 中尝试记录所有命令及其用法。欢迎您加入我们的 [proxmark.org](http://www.proxmark.org/forum/index.php) 论坛，以了解最新消息，寻求帮助或讨论新想法。

# 它是什么
proxmark3是一个强大且通用的射频识别工具，它仅有一副扑克牌的大小，被设计用于窥探、监听和模拟从低频(125kHz)到高频(13.56MHz)标签的一切内容。

![](https://raw.githubusercontent.com/Proxmark/proxmark3/gh-pages/images/wiki/prox3-straight.jpg)

来自原始网站的说明:

该设备几乎可以作用于从低频(125 kHz)或高频(13.56 MHz)的各种类型的 RFID tag。它可以作为一个阅读器。用来窃听另一个阅读器和 tag 之间的事务。它可以从更近的距离分析从空中接收到的信号，例如执行一种攻击，在这种攻击中，我们能够从标签的瞬时功耗中获得信息。它还可以伪造自己是一个 tag。能够执行一些不太明显而有用的操作，这些操作可能对开发工作很有用。
# 它适合我吗？