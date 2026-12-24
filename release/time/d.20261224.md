# 2026.12.24.
日小结

<a id="top"></a>
根据[ego模型时间接口](https://gitee.com/hyg/blog/blob/master/timeflow.md)，本月安排休整和总结，今天绑定模版1(1f)。

<a id="index"></a>
- 21:55~22:54	check: [零散笔记](#20261224215500)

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
<a href="mailto:huangyg@mars22.com?subject=关于2026.12.24.[无名任务]任务&body=日期: 2026.12.24.%0D%0A序号: 5%0D%0A手稿:/home/huangyg/git/draft/2026/20261224.01.md%0D%0A---请勿修改邮件主题及以上内容 从下一行开始写您的想法---%0D%0A">[email]</a> | [top](#top) | [index](#index)
<a id="20261224215500"></a>
## 21:55 ~ 22:54
## check: [零散笔记]

- dev,wujie14pro已安装syncthing并同步。

- 新工作环境
	- \sync: 所用工作环境同步的数据
		- \raw: raw库使用的数据
		- \ego: ...
	- \data: 不需要实时同步，也不需要通过git管理的数据，但是会定期备份。自动备份稳定后再从git转移过来。
		- \asset: 由ego索引、管理，在task之间转移。
			- \draft: 自动备份稳定后，将draft移入这里。
			- \artifact
		- \log: 日志类数据
		- huangyg.kdbx: keepassxc密钥文件
		
	- \git
		- .env: 工作环境的本地信息，主要是envid
		- \note: 个人私有git库，需要版本管理的个人文件。其它entity会有自己的。
			- \env
				- \pub: 所有工作环境共用的数据
					- \init: 初始化一套工作环境的通用工具，主要对内。
						- init.md
						- debian.init.sh
						- windows.init.sh
					- \git: .git文件夹下config等信息
						- readme.md
						- raw.config: raw\.git\config文件
					- config.js: 相对路径等信息
				- \envid: 某工作环境的详细信息，通过git管理。
					- local.md
						- 安装了哪些开发工具
						- 是否允许安装软件
						- 用户的权限等级
						- ...
					- local.init.sh: 对操作系统的初始化脚本，和本地分区、多系统、防火墙等因素有关。
						- git clone不同的库，比如raw的rust版，ds plugin版...
					- local.init.bat
					- boot.sh
					- draft.sh
					- backup.sh
		- \raw
		- \ego

- 现有脚本的整理
	- \raw\last.sh: 功能纳入raw.js中
		- 从\sync\raw\中把当天数据写入\git\raw\
		- 从\git\raw中找到明天的上周日志，修改日期后写入\sync\raw
	- \ego\src\package.json里的缩写
	- \draft\draft.sh: 转移到note中
	- \git\boot.sh：转移到note中
	
