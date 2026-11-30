# 2026.11.30.
日小结

<a id="top"></a>
根据[ego模型时间接口](https://gitee.com/hyg/blog/blob/master/timeflow.md)，本月安排常规工作，今天绑定模版1(1e)。

<a id="index"></a>
- 16:00~16:59	PSMD: [evaluate toolset](#20261130160000)
- 19:00~19:59	check: [零散笔记](#20261130190000)

---
season stat:

| task | alloc | sold | hold | todo |
| :---: | ---: | ---: | ---: | ---: |
| total | 13530 | 600 | 12930 | 0 |
| PSMD | 4000 | 210 | 3790 | 0 |
| ego | 2530 | 60 | 2470 | 0 |
| infra | 2000 | 0 | 2000 | 0 |
| xuemen | 1000 | 330 | 670 | 0 |
| raw | 1000 | 0 | 1000 | 0 |
| learn | 2000 | 0 | 2000 | 0 |
| js | 1000 | 0 | 1000 | 0 |

---
<a href="mailto:huangyg@mars22.com?subject=关于2026.11.30.[无名任务]任务&body=日期: 2026.11.30.%0D%0A序号: 5%0D%0A手稿:/home/huangyg/git/draft/2026/20261130.01.md%0D%0A---请勿修改邮件主题及以上内容 从下一行开始写您的想法---%0D%0A">[email]</a> | [top](#top) | [index](#index)
<a id="20261130160000"></a>
## 16:00 ~ 16:59
## PSMD: [evaluate toolset]

- https://eleuther.ai/
- https://pantheonos.readthedocs.io/en/latest/toolsets/evaluator.html

- 评估大模型的性能、安全等属性，有向前考虑训练语料库的趋势。

---
<a href="mailto:huangyg@mars22.com?subject=关于2026.11.30.[无名任务]任务&body=日期: 2026.11.30.%0D%0A序号: 7%0D%0A手稿:/home/huangyg/git/draft/2026/20261130.02.md%0D%0A---请勿修改邮件主题及以上内容 从下一行开始写您的想法---%0D%0A">[email]</a> | [top](#top) | [index](#index)
<a id="20261130190000"></a>
## 19:00 ~ 19:59
## check: [零散笔记]


- 同步笔记
	- simplenote MCP
	- 直接从本地读出，明天继续。
- Joplin cloud没有免费plan
- https://standardnotes.com
	- 免费版可以同步数据，也比较好导出。
	- 没有共享网页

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
