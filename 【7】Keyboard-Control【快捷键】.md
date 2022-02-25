🌐 Language of this page  : `中文` | [`English`](https://github-com.translate.goog/422658476/MPV-EASY-Player/wiki/%E3%80%907%E3%80%91Keyboard-Control%E3%80%90%E5%BF%AB%E6%8D%B7%E9%94%AE%E3%80%91?_x_tr_sl=zh-CN&_x_tr_tl=en&_x_tr_hl=zh-CN&_x_tr_pto=wapp)

**mpv的快捷键配置文件input.conf中每个按键要如何书写才能被正确识别**

最正确的方式是参照下方mpv源代码文件中【static const struct key_name key_names[] = {】之后的行即可。

https://github.com/mpv-player/mpv/blob/master/input/keycodes.c

比如【空格】要写成【SPACE】，小键盘上的【5】要写成【KP5】

**为什么MPV-EASY Player设置界面没有提供自定义快捷键功能？**

如果你已经使用过mpv（也就是MPV-EASY Player中的【MPV原生GUI】），你会发现它的osc并没有音量控制条，如果你想要改变音量，默认只能够按住非小键盘的9和0来调节，所以在MPV-EASY Player中为了改善这一点，滚轮的滚动功能被强制绑定为音量调节功能，方便日常使用。

input.conf能够自定义所有的快捷键，但在mpv中并不仅仅只是这样，添加的lua、js脚本中也可以添加快捷键用来开启这些脚本提供的功能，这使得分配的快捷键被分散在了多个不同的文件中，并且lua、js脚本中的快捷键往往混合在代码中间，难易提取。

这就使得快捷键的获取、重复快捷键的检测变得异常困难。

更加不幸的是，由于MPV-EASY Player使用类似smplayer的运行方式完全区分开了程序的前端gui和后端（相信我，实际上这种运行方式往往比libmpv更加的合适，因为对普通用户来说随时升级mpv核心更加的简单易懂，对mpv中lua，js脚本的支持也更加简单方便，还能够单独运行和使用mpv），导致当你按下快捷键后，osd中的文字的显示只能够由input.conf中的show text功能负责，当支持多国语言时，input.conf还必须要负责一部分语言功能。例如，当你使用滚轮时，简体中文下是：音量：100%，英文下则是： volume：100%。所以如果自定义快捷键，那么还需要修改show text后对应的文字，这往往又是一个挑战。

幸运的是什么？

作为一个播放器，mpv的日常使用往往并不需要你自定义快捷键，MPV-EASY Player中预设和修改的小部分快捷键已经足够你日常使用，也已经足够的方便，如果你想要自定义某些快捷键，根据上面这些信息，相信我，手动修改input.conf和脚本中的快捷键是一个更加明智和更加简单的选择。

---

[back to top【返回此页顶部】](#)