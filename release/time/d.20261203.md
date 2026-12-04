# 2026.12.03.
日小结

<a id="top"></a>
根据[ego模型时间接口](https://gitee.com/hyg/blog/blob/master/timeflow.md)，本月安排休整和总结，今天绑定模版1(1e)。

<a id="index"></a>
- 19:00~19:59	check: [零散笔记](#20261203190000)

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
<a href="mailto:huangyg@mars22.com?subject=关于2026.12.03.[无名任务]任务&body=日期: 2026.12.03.%0D%0A序号: 7%0D%0A手稿:/home/huangyg/git/draft/2026/20261203.02.md%0D%0A---请勿修改邮件主题及以上内容 从下一行开始写您的想法---%0D%0A">[email]</a> | [top](#top) | [index](#index)
<a id="20261203190000"></a>
## 19:00 ~ 19:59
## check: [零散笔记]

- 修复ego在debian下draft记为绝对路径的bug。
```
已修复。根因：day.js 把 output 存为绝对路径，journal.writebackTodo 只去除 ../../draft/ 前缀，导致绝对路径原样写入 history_drafts；次日 draft.assembleHistoryDrafts 又用 draftrepopath + 绝对路径 拼接，文件不存在，所以昨天内容丢失。
改动：
- src/draft.js：新增 normalizeDraftPath/resolveDraftPath，读取和解析均兼容绝对路径与相对路径。
- src/journal.js：写回 task 元数据时统一规范化 draft 路径（绝对路径 → 2026/xxx.md）。
- src/day.js：生成 readme 时也规范化历史手稿路径。
- src/fix.js：fix-task 可顺带修复已有的绝对路径。
- data/task/PSMD.yaml：已将 4 处绝对路径改为相对路径。
```

- 余额对账。
	- 准备到银行更新营业执照备案。

- simplenote库项目已经验收通过。

- 消费者自主管理健康生活平台：尽量减少干扰，让召集人按自己头脑中构想去施展。
	- 不提交保底部署方案，让实践反馈准确传递到各人，如果hox失败也是每人千元可以重来。
	- 不参与竞聘，避免PSMD相对复杂的人力资源估价影响各人原有思路。
	- 主要观察hox模型的统一问题：各位参与者回去，作为召集人使用hox都会重复出现的问题。争取在解散前拿出升级思路告诉大家。
	- 尽量不宣传PSMD新版本的内容，以免干扰基于旧版本的hox过程。
	- 抓紧把entity、agent新概念落地，如果有值得引入这个平台的内容，先交流再写入参与确认书。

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
