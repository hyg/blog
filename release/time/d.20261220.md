# 2026.12.20.
日小结

<a id="top"></a>
根据[ego模型时间接口](https://gitee.com/hyg/blog/blob/master/timeflow.md)，本月安排休整和总结，今天绑定模版1(1f)。

<a id="index"></a>
- 21:44~22:43	check: [零散笔记](#20261220214400)

---
season stat:

| task | alloc | sold | hold | todo |
| :---: | ---: | ---: | ---: | ---: |
| total | 13530 | 690 | 12840 | 0 |
| PSMD | 4000 | 300 | 3700 | 0 |
| ego | 2530 | 60 | 2470 | 0 |
| infra | 2000 | 0 | 2000 | 0 |
| xuemen | 1000 | 330 | 670 | 0 |
| raw | 1000 | 0 | 1000 | 0 |
| learn | 2000 | 0 | 2000 | 0 |
| js | 1000 | 0 | 1000 | 0 |

---
<a href="mailto:huangyg@mars22.com?subject=关于2026.12.20.[无名任务]任务&body=日期: 2026.12.20.%0D%0A序号: 5%0D%0A手稿:/home/huangyg/git/draft/2026/20261220.01.md%0D%0A---请勿修改邮件主题及以上内容 从下一行开始写您的想法---%0D%0A">[email]</a> | [top](#top) | [index](#index)
<a id="20261220214400"></a>
## 21:44 ~ 22:43
## check: [零散笔记]

- inotify实例接近上限
```
max_user_instances=128，uid 1000 当前用了 118/128（92%，其中 24 个实例的 watch 数为 0）；max_user_watches=65536，实际只有 1241（约 2%）。所以触及上限的是 inotify 实例（首次调用 inotify_init() 时在内核中建立一个实例），监视对象本身很少，也不是你手动配置的。
当前主要占用实例的进程如下（实时会波动）：
进程	实例	watches
plasmashell	12	26
krunner	9	14
WeChatAppEx	7	7
kded6	5	45
xdg-desktop-portal-kde	5	6
anytype	5	4
wechat	4	6
konsole	4	3
wireplumber	3	3
opencode	2	972
opencode 是监视对象（watch）最多的进程（项目目录/node_modules），但实例只占 2 个；实例主要被 KDE 组件、微信、Anytype 等分摊。发出这个通知的是已安装的 kde-inotify-survey 软件包。
查看命令：
# 推荐：Debian 仓库自带，可直接看每个进程的实例/watch 数
sudo apt install inotify-info
inotify-info            # 汇总
inotify-info -vv 218228 # 查看某进程的 fdinfo 和 inode（可能较慢，路径需扫描解析）

# 不安装工具，直接看原始数据
sysctl fs.inotify.max_user_instances fs.inotify.max_user_watches fs.inotify.max_queued_events
ls -l /proc/<pid>/fd | grep inotify          # 每个 anon_inode:inotify = 一个实例
grep '^inotify wd:' /proc/<pid>/fdinfo/* | wc -l   # watch 总数
注意：内核不直接在 /proc 暴露 watch 的路径，fdinfo 中只有 ino:、sdev: 和事件 mask:。看具体路径可用：
sudo apt install strace
sudo strace -f -e trace=inotify_init1,inotify_add_watch -p <pid>
这只显示 attach 之后新增的 watch；已存在的 watch 可用 inotify-info -vv 或 eBPF 工具查看。
建议直接提高上限（只在 /usr/lib/sysctl.d/30-localsearch.conf 中设置了 watches=65536，没有配置 instances）：
# 临时生效
sudo sysctl fs.inotify.max_user_instances=1024

# 永久生效
sudo tee /etc/sysctl.d/99-inotify.conf >/dev/null <<'EOF'
fs.inotify.max_user_instances = 1024
fs.inotify.max_user_watches = 262144
EOF
sudo sysctl --system
max_user_instances 是按 UID 限制的，调大即可消除此警告；watches 目前占用很低，262144 只是留余量。关闭不用的微信、Anytype 等也能减少实例数，但不如直接提高上限方便。
```

- 笔记本已经寄回。 针对厂家驱动和主板设计的缺陷做好两手准备：
	- 手机服务单和客服对话，提出更换主板；
	- 使用默认驱动和nomodeset模式，保证基本办公需要。
- 工作环境的升级
	- PC
		- debian
			- ~\下载
				- samba共享访问，需要密码。
			- ~\asset
			- ~\workspace
				- config.yaml 保存不同工作环境的本地参数
				- ...\scripts 集中保存脚本
				- \PC
					- init.sh：从安装结束开始部署整套工作环境。一般从网上git库手工下载单个文件然后执行。
				- \wujie14pro
					
	- 笔记本
		- debian
			- ~\ 下download、asset 分别ln到ntfs格式的data分区的文件夹
			- ~\workspace 在自己分区，因为有些工具不能跨平台复用。比如node_modules。
			
		- windows
			- d:作为data分区
				- download
				- asset
				- workspace
