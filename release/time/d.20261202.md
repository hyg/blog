# 2026.12.02.
日小结

<a id="top"></a>
根据[ego模型时间接口](https://gitee.com/hyg/blog/blob/master/timeflow.md)，本月安排休整和总结，今天绑定模版1(1e)。

<a id="index"></a>
- 16:00~16:29	PSMD: [整理default模型](#20261202160000)
- 19:00~19:59	check: [零散笔记](#20261202190000)

---
season stat:

| task | alloc | sold | hold | todo |
| :---: | ---: | ---: | ---: | ---: |
| total | 13530 | 630 | 12900 | 0 |
| PSMD | 4000 | 240 | 3760 | 0 |
| ego | 2530 | 60 | 2470 | 0 |
| infra | 2000 | 0 | 2000 | 0 |
| xuemen | 1000 | 330 | 670 | 0 |
| raw | 1000 | 0 | 1000 | 0 |
| learn | 2000 | 0 | 2000 | 0 |
| js | 1000 | 0 | 1000 | 0 |

---
<a href="mailto:huangyg@mars22.com?subject=关于2026.12.02.[无名任务]任务&body=日期: 2026.12.02.%0D%0A序号: 5%0D%0A手稿:/home/huangyg/git/draft/2026/20261202.01.md%0D%0A---请勿修改邮件主题及以上内容 从下一行开始写您的想法---%0D%0A">[email]</a> | [top](#top) | [index](#index)
<a id="20261202160000"></a>
## 16:00 ~ 16:29
## PSMD: [整理default模型]

- 按entity、agent的新定义，defualt模型是没有从个人的ego项目分立，没有显性root条款吟哦无法合并的情况。各方以个人领域task模仿共同体成员行为，差异累计到一定程度再博弈、重新约定伪共同体的纸面规则，进入下一轮恶性循环。
- 具体的形式描述等PSMD新定义稳定再编写。

---
<a href="mailto:huangyg@mars22.com?subject=关于2026.12.02.[无名任务]任务&body=日期: 2026.12.02.%0D%0A序号: 7%0D%0A手稿:/home/huangyg/git/draft/2026/20261202.02.md%0D%0A---请勿修改邮件主题及以上内容 从下一行开始写您的想法---%0D%0A">[email]</a> | [top](#top) | [index](#index)
<a id="20261202190000"></a>
## 19:00 ~ 19:59
## check: [零散笔记]

- simplenote库还没有完成。
- 安装source code pro字体
	- ttf、	otf文件下载复制到~/.fonts/source-code-pro文件夹下，要mkdir -p。
	- fc-cache -f -v
	
- 收到消费合作社平台邀请，先稳定一下ego、PSMD进展，大致评估项目天花板再定接口。
	- 实例化做的比较完善了。
	- 准备认缴1元人民币、提交一个保底部署方案参与（会务费照出），在出现僵局时：
		- 整合前几名部署方案，修改自己的保底部署方案收拢资源，以防失败。
	- 抓紧把entity、agent新概念落地，草拟保底部署方案后提交参与确认书。

---

- entity的本体和代理agent确实需要分开。workspace构造也不同。
	- entity是委托者，agent是受托者。
- agent workspace
	- data
		- asset
		- log
	- worker | ego
		- doc
		- src
		- bin
	- public interface | .well-known
	- trustor interface | raw

- entity workspace
	- data
	- worker | ego
		- doc
		- src
		- bin
	- public interface | .well-known
	- root | raw
		- doc
		- src
		- bin

- entity可以把一个agent分立出去成为entity。
	- 需要把agent对委托者接口换成根条款（不可修订、紫修订条款）。
	- trustor insterface -> root
- entity可以合并成为entity。
- 通过COM可以部署成为entity 实例。

---

- data->asset
	- draft：doc、protocol、code...
	- 考虑entity的spilt、joint
	- asset、token等资源以task专户为单位，由entity的ego调度。
- agent有两种
	- 另一个entity的孪生agent
	- 一个独立的entity：智能设备


- entity：包括物理和数字形态的资产、知识、行为。物理和数字形态一方是部分的（daemo）n，另一方是本体（entity）。
- 先利用现有项目群，提炼出daemon的长期框架。然后设计纯数字entity的架构。
- DigitalTwin | Daemon
	- asset
		- draft
			- 2026
		- tmp
			- food.yaml
			- health.yaml
			- draft.1.md
			- draft.check.md
	- deploy
		- sop
		- src
			- ego
				- asset.yaml: asset index
			- infra
			- script: sh,bat...
		- bin
		- 
	- public
		- log
		- view
		- interface.json (openapi)

- DigitalEntity | Entity
	- asset
		- COM
		- COD
			- member: [entity]
		- log
	- deploy
	- public

---

- draft(private)
	- 2026
	- tmp
		- food.yaml
		- health.yaml
		- draft.1.md
		- draft.check.md
	- config.yaml
- 
- workspce(public)
	- src
		- entity
			- raw
				- skill
				- build.js(data->view)
			- ego
		- project
			- PSMD
			- xuemen
		- infra
			- encrypt
			- DataMasking
			- net
				- p2p
			- engine
				- COM
				- COD
	- exe
		- moduleA
			- openapi.json
		- moduleB
	- data
		- schema
		- raw
			- food
			- health
		- ego
			- day
			- season
			- voucher
			- task
		- PSMD
		- xuemen
			- voucher
			- task
	- view
		- raw
		- ego
		- PSMD
		- xuemen
	- config.yaml
		- private_path

- 自然人、智能设备、共同体统一。
- COD的部署-> 成员，嵌套部署。
- 知识在data，定期扫描知识元数据，产生父任务：
	- vat：问题空间+解空间、假设、前提...
- agent的workspace
	- 去用户的workspace领任务，赚token然后支付自己的raw。
- entity之间委托、受托任务：白名单、委托的传递
	- 任务的分类、分层
