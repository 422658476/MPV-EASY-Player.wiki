🌐 Language of this page  : `中文` | [`English`](https://github-com.translate.goog/422658476/MPV-EASY-Player/wiki/%E3%80%908%E3%80%91MPV-EASY-Player-for-mac-and-linux%E3%80%90%E5%9C%A8mac%E5%92%8Clinux%E4%B8%8B%E4%BD%BF%E7%94%A8MPV-EASY-Player%E3%80%91?_x_tr_sl=zh-CN&_x_tr_tl=en&_x_tr_hl=zh-CN&_x_tr_pto=wapp)

**linux**

**linux**（下方的~代表的是linux下的home分区，.config是一个隐藏文件夹，需要文件管理器开启【显示隐藏文件】才能看到，【mpv】文件夹可能需要自行创建）：

~/.config/mpv/XXXXXXX  (根据下方信息 从下面2条中选一个)

>>~/.config/mpv/lua-settings   (如果使用mpv 0.28.2 2018-3-30前的版本)

>>~/.config/mpv/script-opts    (如果使用mpv 2018-3-30后的版本)  


~/.config/mpv/scripts

~/.config/mpv/mpv.conf

~/.config/mpv/mpv-easy-data

***

**mac**

**mac**（下方的~代表的是mac下的【个人目录】也就是home文件夹，.config是一个隐藏文件夹，需要【个人目录】下Command+Shift+G后输入.config后进入，【mpv】文件夹可能需要自行创建）：

![](https://github.com/422658476/MPV-EASY-Player/blob/master/img/mpv-easy-player-mac.jpg)

![](https://github.com/422658476/MPV-EASY-Player/blob/master/img/mpv-easy-player-in-mac-os-x.png)

【个人目录】=finder->mac->mac系统分区->用户文件夹->用户名文件夹

mac没有home？no no no

使用mac系统的绝大部分人【个人目录】应该都放在了系统分区，如果你已经给mac分过区，并且使用过【设置】-【用户与群组】-【当前用户】右键菜单-【高级选项】-【个人目录】，那么可以把【个人目录】像linux一样挂载到非系统目录下，这样的好处显而易见，个人资料和设置与系统完全分离，重装系统最为干净。

~/.config/mpv/XXXXXXX  (根据下方信息 从下面2条中选一个)

>>~/.config/mpv/lua-settings   (如果使用mpv 0.28.2 2018-3-30前的版本)

>>~/.config/mpv/script-opts    (如果使用mpv 2018-3-30后的版本)  

~/.config/mpv/scripts

~/.config/mpv/mpv.conf

~/.config/mpv/mpv-easy-data

**mpv for mac**的某些缺陷（0.28.2时存在的）

mpv for mac在osc样式方面的显示是有缺陷的，表现在于使用seekbarstyle参数更改osc进度条样式后，进度条的样式依旧不变或者显示的是和说明文档中不一样的样式，所以，如果你遇到了这个问题，请打开下方这个配置文件

~/.config/mpv/lua-settings/osc.conf

>>上方适用于mpv 0.28.2 2018-3-30前的版本，如果使用mpv 2018-3-30后的版本，lua-settings请换成script-opts

使用#号注释掉seekbarstyle这行，也就是

seekbarstyle=***  ---->  #seekbarstyle=***

如果还是有osc方面的问题，可以顺便注释一下同一文件中的layout这行，也就是

layout=***  ---->  #layout=***

如果添加osc.lua且layout=box时，osc没有变为修改后的样式，那么请尝试修改你添加的那个额外的osc.lua

~/.config/mpv/scripts/osc.lua

把文件中的代码

layouts["bottombar"]改成layouts["box"] 同时 layouts["box"]改成layouts["bottombar"]，也就是进行互换。

因为mpv for mac可能不会读取layout=*** 这个设置，而是直接忽略并强行使用layout=bottombar，由于修改的样式在layout=box时才会生效，mpv for mac只会强行读取layout=bottombar处的代码时，通过上方代码的互换，可以把修改后的样式代码从box样式下转移到bottombar样式下。


---

[back to top【返回此页顶部】](#)