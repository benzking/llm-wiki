---
title: "从 22 个端点到 1 个 CLI：我是怎么把腾讯 IMA 官方 OpenAPI 包装成 Hermes Agent 技能的"
aliases:
  - tencent-ima-hermes 技能开发记录
  - IMA OpenAPI Hermes 包装经验
author: 常晓辉
source: 微信公众号
url: "https://mp.weixin.qq.com/s/dmA5n6YF6Xv_aTjPUaXhaQ"
date: 2026-06-04
tags:
  - 知识库
  - IMA
  - Hermes
  - OpenAPI
  - 技能开发
  - 开源贡献
  - 真实用户反馈
---

> 本文为真实用户「常晓辉」对腾讯 IMA OpenAPI 包装成 Hermes Agent 技能的开发经验分享，收录于 llm-wiki 的「真实用户反馈」板块。

---

> 第一次给开源社区做贡献，我没改一行腾讯的源码，只是把官方给的工具"翻译"成 Agent 能听懂的话。但这件事让我重新理解了"基于原版改造"这 7 个字的重量。

"改造"不等于"fork"。标注清楚"我做了什么"比"我做得多好"更难——商业产品的 OpenAPI 往往比文档多出 30% 灰色能力，你得自己找。

---

## 1. 起点：商店没我想要的

我不是第一个想做这个的人。Hermes Agent 的技能商店里早就有 `tencent-ima-skill` v1.0.1，2.7k 次下载，clawhub 标记 `clean`。我装上跑了 5 分钟，关掉，理由只有一条——它是"控制桌面应用"的路线，要的是 cookie + bkn。我用的是 OpenAPI，要的是 clientId + apiKey，**路线不兼容**。

商店里"有"不等于"我能用"——工具的路线错了，比"没有"还让人烦。选错实现路线，比选错技术栈代价更高。

更现实地讲：我不想在 cookie 体系里赌账号安全。腾讯对 cookie 滥用是有风控的，我一个 2 年的老账号不想因为跑个脚本被封。OpenAPI 的 clientId + apiKey 是腾讯为机器访问设计的正经凭证，用它我心里踏实。

---

## 2. 动手：基于腾讯官方 v1.1.7 改造

真正的活儿从这里开始。我从腾讯 ima 官方下载页拿到 `ima-skills-1.1.7.zip`，跟商店版做了对比清单，确认它的覆盖面更大且用官方凭证。基于这个版本，我做了 4 项改造：

1. **OpenClaw 风格 frontmatter → Hermes 风格**（让 hermes 知道这个 skill 存在、怎么触发、需要什么凭证）
2. **写 `bin/ima` POSIX 桥接**（22 个子命令覆盖全部 16 个文档化端点 + 1 个便利封装 + 5 个探针发现）
3. **凭证路径对齐 Hermes `.env` 约定**（`IMA_OPENAPI_CLIENTID` / `IMA_OPENAPI_APIKEY`，让 hermes 自动加载）
4. **探针发现 5 个未文档化端点**

改造的底线：**不**发明新 API 端点、**不**删改原版字段名——这是我能给原作者最大的尊重，也是给下游用户最大的保护。如果腾讯以后改了字段名，我能跟着改；如果我发明了字段，腾讯改了之后我就废了。

写 `bin/ima` 的 6 小时比写探针的 3 小时还多——CLI 桥接是**给未来人**写的，不是给机器。

---

## 3. 最有价值的发现：5 个未文档化端点

做完 16 个文档化端点我没停手，做了一件作者没明说但 OpenAPI 没禁止的事：**穷举探针**。我对 `ima.qq.com/openapi/...` 的 50+ 候选路径发 POST，看哪个返回非 `retcode=0`。结果是 **5 个端点**真存在但 SKILL.md 没写：

- `openapi/wiki/v1/create_folder` —— **创建文件夹** ✅
- `openapi/wiki/v1/create_knowledge_base` —— 创建新知识库
- `openapi/wiki/v1/move_knowledge` —— 在 KB 间/内移动条目
- `openapi/note/v1/add_notebook` —— 创建笔记本
- `openapi/note/v1/rename_notebook` —— 重命名笔记本

**但更重要的发现是反面的：** 所有 delete 变种、所有 move folder、所有 delete kb entry——腾讯路由层**硬拒绝**（`retcode≠0`）。OpenAPI 整体**不开放**"删/改/移"能力。这是产品决定，不是技术疏漏。

> 探针告诉你两件事：能力边界在哪、不能做什么——后者比前者更有价值。

---

## 4. 三个意外发布关

我以为代码写完就结束了。错了。

clawhub 审核第一天给我的反馈是 3 条 "unsupported files"：

1. `bin/ima`——它是可执行文件，没后缀 → **改名 `bin/ima.sh`**，文档 23 处引用全改
2. `LICENSE`——文档说认可 text-based 文件，**审核不认** → 内容挪进 README 的 License 段
3. `.gitignore`——同上，**审核不认** → 移出发布包（Git 仓里仍可有，但不进发布版）

整个过程让我学到的最大教训：**先看商店审核规则再写代码**。不是反过来。

> 商店审核反馈是礼物，不是打击——它把你变成"在 X 商店能用的人"。

---

## 5. 三类声明的取舍

我花了比写代码更多的时间想这 3 类声明放哪、写什么：

1. **"基于腾讯官方 v1.1.7 改造"**——写进 SKILL.md frontmatter、README.md 顶部、`_meta.json`。三处冗余，但每处目标读者不同（Agent / 人 / 商店爬虫）
2. **"删除/移动/重命名相关指令正在开发中"**——探针已证无端点。写"在开发中"是因为 hermes 路线可以走 cookie 自动化曲线，**未来可做**，不是许诺
3. **完整改造清单**——不是夸，是透明。**不**藏短板

> 写声明比写代码难：代码错了可以改，声明错了**信任**坏了。

我做这件事之前想了一晚上：要不要写"完全替代官方"？算了，**官方是源头**，我是翻译。

---

## 6. 邀请使用 + 反馈

这个 skill 不只属于我——它属于所有"在 ima 里攒了一堆知识库、又想让 AI agent 顺手调一下"的人。

- **如果你是 IMA 重度用户**：装上之后试着让 agent "在 ima 里搜下 XX"，感受一下 22 个子命令把整个 ima 装进 agent 嘴里的体验。
- **如果你是 Agent 开发者**：`bin/ima` 22 个子命令**全部纯 JSON 输出**，可以直接喂给任何 LLM 当 tool use。
- **如果你是腾讯 IMA 团队**：删除/移动/重命名如果能在 OpenAPI 暴露，是给整个生态的礼物。

反馈方式：GitHub Issues / clawhub 评论 / 微信。

---

## 7. 最终交付清单

这个 skill 叫 `tencent-ima-hermes`，发布在 clawhub + GitHub 双仓：

- 22 个 CLI 子命令（笔记 6 + 知识库 10 + 便利封装 1 + 未文档化 5）
- 一行安装：`hermes skills install tencent-ima-hermes`
- 凭证从 `~/.hermes/.env` 读（`IMA_OPENAPI_CLIENTID` / `IMA_OPENAPI_APIKEY`）
- 完整文档 16 个文件 220KB

---

## 8. 我的反思

第一次给开源社区做贡献，**学到的不是技术，是三件事**：

1. **审核规则优先于实现**：下次开 skill，第一件事是看目标商店的 `skill-format` 文档，不是写代码
2. **声明是产品的一部分**：基于原版改造的，"我做了什么"和"我**没**做什么"都得写
3. **不要给下游留坑**：字段名不能改、API 路径不能改——让上游 PR 有路径可以走

> 第一次贡献的价值，不在于做得多好，而在于**做完了 + 敢说"我做了什么"**。
> 改造者的诚实，是开源的信用货币。

---

## 参考链接

- [docs.openclaw.ai/clawhub/skill-format](https://docs.openclaw.ai/clawhub/skill-format)
- [GitHub Issues](https://github.com/wat2012/tencent-ima-skill/issues)
- [clawhub 仓库](https://clawhub.ai/wat2012/tencent-ima-hermes)
- [GitHub 仓库](https://github.com/wat2012/tencent-ima-skill)
