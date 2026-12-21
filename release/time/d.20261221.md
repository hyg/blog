# 2026.12.21.
日小结

<a id="top"></a>
根据[ego模型时间接口](https://gitee.com/hyg/blog/blob/master/timeflow.md)，本月安排休整和总结，今天绑定模版1(1f)。

<a id="index"></a>
- 19:50~20:49	check: [零散笔记](#20261221195000)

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
<a href="mailto:huangyg@mars22.com?subject=关于2026.12.21.[无名任务]任务&body=日期: 2026.12.21.%0D%0A序号: 5%0D%0A手稿:/home/huangyg/git/draft/2026/20261221.01.md%0D%0A---请勿修改邮件主题及以上内容 从下一行开始写您的想法---%0D%0A">[email]</a> | [top](#top) | [index](#index)
<a id="20261221195000"></a>
## 19:50 ~ 20:49
## check: [零散笔记]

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
				- \sync:用syncthing同步的文件夹，存放当天手稿，每天开始时生成初稿、结束时git归档。
					
	- 笔记本
		- debian
			- ~\ 下download、asset 分别ln到ntfs格式的data分区的文件夹
			- ~\workspace 在自己分区，因为有些工具不能跨平台复用。比如node_modules。
				- \sync
		- windows
			- d:作为data分区
				- download
				- asset
				- workspace
					- \sync
	- server
		- ubuntu
			- \sync

- 增加笔记本往pc备份。
- 增加ssh密钥口令，考虑放入KeepassXC管理。
- 笔记本debian端thunderbird已经配置好，windows还没有。
