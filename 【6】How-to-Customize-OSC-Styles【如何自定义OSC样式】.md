🌐 Language of this page  : `中文` | [`English`](https://github-com.translate.goog/422658476/MPV-EASY-Player/wiki/%E3%80%906%E3%80%91How-to-Customize-OSC-Styles%E3%80%90%E5%A6%82%E4%BD%95%E8%87%AA%E5%AE%9A%E4%B9%89OSC%E6%A0%B7%E5%BC%8F%E3%80%91?_x_tr_sl=zh-CN&_x_tr_tl=en&_x_tr_hl=zh-CN&_x_tr_pto=wapp)

![](https://github.com/422658476/MPV-EASY-Player/blob/master/img/mpv-easy-player-4.png)

![](https://github.com/422658476/MPV-EASY-Player/blob/master/img/mpv-easy-player-4-1.png)

**看到上面图上这些osc样式了吗？它们不仅可以存在于mpv-easy player中，你使用的mpv的osc也可以变成这样。**

操作步骤也非常简单，只需要：

从[【mpv-easy-data/osc-style】](https://github.com/422658476/MPV-EASY-Player/tree/master/mpv-easy-data/osc-style)中下载所有osc-XXX.lua文件。这些lua文件都是mpv-easy player原创（修改自官方的osc.lua），每一个代表一种或者多种风格。

**比如【osc-mpc-be-blue-box-bar-or-knob-20-60.lua】，为什么这个lua的文件名这么长？**

这是因为它的命名规范为【文件名-osc样式-进度条样式-osc透明度范围-osc透明度范围.lua】，也就是说这个文件名在

>osc样式=box

>进度条样式=bar或者knob

>osc透明度=在20-60之间

才会带有最好的显示效果。

**如何操作才能让例子中的【osc-mpc-be-blue-box-bar-or-knob-20-60.lua】生效呢？**

1、把osc-mpc-be-blue-box-bar-or-knob-20-60.lua重命名成osc.lua

2、把重命名后的osc.lua复制到portable-data\scripts文件夹下，覆盖portable-data\scripts\osc.lua这个同名文件

3、打开portable-data\lua-settings\osc.conf文件，修改成这样

>>上方适用于mpv 0.28.2 2018-3-30前的版本，如果使用mpv 2018-3-30后的版本，lua-settings请换成script-opts

>layout=box

>seekbarstyle=bar

>boxalpha=45

4、osc样式、进度条样式、osc透明度范围就是对应layout、seekbarstyle、boxalpha这三个参数，更改好osc.conf文件后，重新运行mpv就可以看到osc的样式改变了。

如果你想要自己制作这样的OSC外观样式呢？

**教程【如何制作MPV-EASY Player/MPV Player的OSC外观样式】：**

https://www.rjno1.com/modify-mpv-osc-style/

---

[back to top【返回此页顶部】](#)