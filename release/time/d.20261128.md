# 2026.11.28.
日小结

<a id="top"></a>
根据[ego模型时间接口](https://gitee.com/hyg/blog/blob/master/timeflow.md)，本月安排常规工作，今天绑定模版1(1f)。

<a id="index"></a>
- 18:13~19:12	check: [零散笔记](#20261128181300)

---
season stat:

| task | alloc | sold | hold | todo |
| :---: | ---: | ---: | ---: | ---: |
| total | 13530 | 540 | 12990 | 0 |
| PSMD | 4000 | 150 | 3850 | 0 |
| ego | 2530 | 60 | 2470 | 0 |
| infra | 2000 | 0 | 2000 | 0 |
| xuemen | 1000 | 330 | 670 | 0 |
| raw | 1000 | 0 | 1000 | 0 |
| learn | 2000 | 0 | 2000 | 0 |
| js | 1000 | 0 | 1000 | 0 |

---
<a href="mailto:huangyg@mars22.com?subject=关于2026.11.28.[无名任务]任务&body=日期: 2026.11.28.%0D%0A序号: 5%0D%0A手稿:/home/huangyg/git/draft/2026/20261128.01.md%0D%0A---请勿修改邮件主题及以上内容 从下一行开始写您的想法---%0D%0A">[email]</a> | [top](#top) | [index](#index)
<a id="20261128181300"></a>
## 18:13 ~ 19:12
## check: [零散笔记]

- doublecommander不能输入中文。
```
Double Commander 是 GTK2 版（doublecmd-gtk），运行在 KDE Wayland 下（GTK2 走 XWayland），而系统里：
没有 GTK2 的 fcitx5 输入法模块（/usr/lib/.../gtk-2.0/2.10.0/immodules/ 只有 im-xim.so、im-ibus.so，缺 im-fcitx5.so）
正在运行的 DC 进程环境里 GTK_IM_MODULE / XMODIFIERS 全为空 → GTK2 无法把按键交给 fcitx5，所以搜索栏打不出中文。

debian13.sh
- 注释里的 doublecmd-gtk → doublecmd-qt（:14）
- 新增开关 INSTALL_FCITX（默认 1，:58）
- 新增 install_fcitx()（:147）：安装 fcitx5、fcitx5-chinese-addons、gtk3/gtk4/qt5/qt6 前端、kde-config-fcitx5、im-config、fcitx5-rime，并写入 ~/.config/environment.d/10-fcitx5.conf
- 主流程调用 optional install_fcitx（:650）
- verify 提示 gtk→qt（:636）
- bash -n 语法通过
debian13.md
- 三处 doublecmd-gtk → doublecmd-qt（:3、:30、:452）
- 快照表新增"输入法 fcitx5"一行（:29）
- 新增 4.1 中文输入法（fcitx5）（:133 起）：说明 KDE Wayland 不执行 Xsession.d、需写 environment.d，含安装命令与验证方法
- 覆盖变量示例加 INSTALL_FCITX=0；第 9 节自动化清单补"中文输入法"
boot.md（不改会被它装回 GTK 版）
- doublecmd-gtk → doublecmd-qt（:33、:40、:95、:148、:150）
- 补充 fcitx5 依赖提示（:43）
```
	- note库已经更新
- micro里ctrl-e 然后bind "Alt-r" "command-edit:replace -a "
	- 或者nano ~/.config/micro/bindings.json，加入"Alt-r": "command-edit:replace -a "

- 菜单里启动游戏失败
```
游戏其实都装了，二进制在 /usr/games（如 iagno=黑白棋、sol、openttd），但你的 KDE 图形会话 PATH 里没有 /usr/games：
systemctl --user show-environment → PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin
所以菜单里游戏都提示"找不到程序"。/usr/games 只在 /etc/profile/login.defs 里对登录 shell 生效，GUI 会话拿不到。给图形会话补上 PATH 即可。
```

- AI时代的民主集中制：
	- 成员认知的向下锋面，父任务（维护子任务的问题空间、解空间和依赖）维护者组成成员代表会议（权力部门），任免决策部门。
	- 决策部门任免执行部门负责人，负责决策级规章未界定事项的直接指挥和执行级规章。
	- 下级组织是上级组织的“成员”。
