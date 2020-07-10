# 介绍
这个主页由全世界的爱好者进行维护，他们不断改进维护 Proxmark3 的功能。此项目最初由 Jonathan Westhues 进行设计和开发，并采用GPL协议进行开源。我们建议您访问他的[网站](http://cq.cx/proxmark3.pl)，阅读有关他制作 Proxmark3 的原始文章，并了解从基本的 [prox](http://cq.cx/prox.pl) 到 [markII](http://cq.cx/proxmarkii.pl) ，到最终版的 [Proxmark3](http://cq.cx/proxmark3.pl) 的开发历史。特别提示：在 Jonathan 的个人网站上有关于这个开发板的部分文章可能已经过时了, 一些最新的功能继续由其他的爱好者进行开发, 例如，[Gerhard de Koning Gans](http://gerhard.dekoninggans.nl/proxmark/software) 添加了对 ISO-14443a 的支持，还有许多其他的爱好者利用自己的业余时间对 Proxmark3 进行新的功能开发。

为了进一步帮助 Proxmark3 的初学者，我们在此 Wiki 中尝试记录所有命令及其用法。欢迎您加入我们的 [proxmark.org](http://www.proxmark.org/forum/index.php) 论坛，以了解最新消息、寻求帮助或讨论新想法。

# 它是什么
Proxmark3 是一个强大且通用的 RFID（射频识别）工具，它仅有一副扑克牌的大小，被设计用于窥探、监听和模拟从低频(125kHz)到高频(13.56MHz) tag 的一切内容。

![](https://raw.githubusercontent.com/Proxmark/proxmark3/gh-pages/images/wiki/prox3-straight.jpg)

来自原始网站的说明:

该设备几乎可以作用于从低频(125 kHz)或高频(13.56 MHz)的各种类型的 RFID tag。它可以作为一个阅读器。用来窃听另一个阅读器和 tag 之间的事务。它可以从更近的距离分析从空中接收到的信号，例如执行一种攻击，在这种攻击中，我们能够从标签的瞬时功耗中获得信息。它还可以伪造自己是一个 tag。能够执行一些不太明显而有用的操作，这些操作可能对开发工作很有用。

# 它适合我吗？
需要指出的是，Proxmark3并不适合初学者。如果您还不太熟悉电子设备，嵌入式编程，一些RF设计和ISO标准，那么该设备可能会给您带来更多的挫败感！不了解RFID背后基本原理的用户可能会难以使用该设备。

如果了解上述内容，并且动手能力很强，你可以自己尝试制作 Proxmark3。Eagle PCB 设计图，gerber 文件等都是免费获取。这里有一个更新的组件清单，可以帮助您从主要供应商处进行采购，或者您也可以其他地方购买现成的开发板。

* [Lab401 (FR)](https://lab401.com/)
* [Hacker Warehouse (US)](https://www.hackerwarehouse.com/)

商店评论 你可以在这里找到[网上商店的评论](http://www.proxmark.org/forum/viewforum.php?id=17)

Proxmark3 是RFID的开发工具。通常具有最新固件的 Proxmark3 即可“开箱即用”，它可以在低频和高频的模式下进行接收和输出的跟踪，这非常有用，它可以解码许多不同的 tag 类型，可以在 ISO 15693 和ISO 14443 a 和 b 中进行某些操作模式，如果你想充分的利用此设备，你应该升级你的固件到最新的。

只要您想，你就可以在FPGA中进行编程，在 RF 层上添加更高级别的功能，哪怕不懂得 VHDL 也可以，但是如果您想更深入地学习并且让 Proxmark3 支持新的调制，则需要修改FPGA Verilog代码，如果您有动力或者已经是该领域的专业人士这会是一个非常有趣的练习，但是如果您刚入门，这会是一件耗时的事情。

现在，您对这个工具是否有一些好的想法了！

对此还感兴趣吗？您可以继续 Wiki 的[入门](https://github.com/d4rk30/Proxmark3-wiki-Chinese-version/wiki/%E5%85%A5%E9%97%A8)部分。