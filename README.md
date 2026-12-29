<div align="center">

![川大开源寻宝录 项目横幅](assets/readme-banner.svg)

# 川大开源寻宝录

**从校园生活到独立开发，发现有实际价值的资源。**

[校园常用](#daily)　·　[学习资源](#study)　·　[阅读与日程](#reading)　·　[Agent 与工具](#agent)　·　[文章精读](#posts)　·　[来源与许可](#sources)

</div>

**非官方 · 2026-12-29 核验**　与四川大学及各项目无隶属或背书关系。校务信息请以当年、当学期和所在学院的通知为准。收录范围包括川大直接相关资源和沿公开贡献、文章引用发现的通用作品。后者不代表川大出品。

## 按需求找到资源

| 你正在做什么？ | 入口 |
| --- | --- |
| 抢课前查余量、课程号、找二课 | [校园实用工具](#daily) · [课程与选课](#campus) |
| 创高体育理论考前复习 | [体育理论工具](#daily) |
| 期末找课程笔记、习题与真题 | [Yurri 课程资料库](https://github.com/hungryeleven/SCU-CS-Class-Materials) · [计算机基础资源](#study) |
| 做阅读器、单词本、个人日程 | [阅读与日程](#reading) |
| 开发 Agent、MCP、自动化工具 | [Agent 与工具](#agent) |
| 了解实习、升学、项目经验 | [文章精读](#posts) |

## 10 个值得深入探索的新发现

| # | 从这里打开 | 第一次打开时，试着回答一个问题 |
|---|---|---|
| 01 | [星引 Lodestar](https://github.com/LStar404/lodestar) | AI 生成的笔记，怎样点一下就回到教材里的证据？ |
| 02 | [医不帮的复习测试](https://github.com/nanguaguag/yibubang/blob/main/test/daily_review_service_test.dart) | 同一题出现在两本题库里，怎样只复习一次，又不丢出处？ |
| 03 | [川大本科中英文课程简介](https://jwc.scu.edu.cn/info/1059/9722.htm) | 两门课名字差不多，怎样按课程号查内容？ |
| 04 | [DevMate](https://github.com/L77Doncic/devmate) | 编程 Agent 卡在同一个错误上，谁负责让它停下来？ |
| 05 | [从简单的机器人到 AI Agent](https://blog.jeanhua.cn/2026/03/15/8ecad280f764/) | 接入很多 MCP 工具后，能否等用到时再加载定义？ |
| 06 | [iCalClassIsland](https://github.com/wjj-8283/iCalClassIsland) | 离下一节课还有多久？怎样把日历变成一眼能读懂的状态？ |
| 07 | [川大计算机网络笔记](https://the-brotherhood-of-scu.github.io/network_docs/Application%20Layer/Overview.html) | 在浏览器打开一个网址，DNS、HTTP 和 TCP 各做了什么？ |
| 08 | [agent-search](https://github.com/jeanhua/agent-search) | 搜索结果只有摘要，怎样把链接变成可供阅读器使用的正文？ |
| 09 | [背诵助手 reciteone](https://github.com/JMK712/reciteone) | 从读原句到遮住生词再到自评，能否全程不碰鼠标？ |
| 10 | [Vibe Coding 入门指南](https://ff66ccff.github.io/2026/09/08/%E9%80%9F%E6%88%90%E8%B7%AF%E7%BA%BF/) | 做完一个 DDL 管理器后，能否解释自己的数据库和异步代码？ |

[选课与校园](#campus) · [计算机基础](#study) · [阅读与日程](#reading) · [Agent 与工具](#agent) · [文章精读](#posts) · [旧作与线索](#leads) · [出处与方法](#sources)

**读法**　★ 为优先收藏。项目后的年月取核验时默认分支最新提交，含文档、合并或自动更新，不等同于稳定版日期。2026-10 至 12 月有提交视作近期有活动，更早的按日期判断。只把上游明确放弃的项目标为停更。**许可待核**表示未确认适用授权，建议先阅读，不预设可复制或分发。文中练习是编者建议。

<a id="campus"></a>
## 选课、跨专业与校园生活

### 先查课程，再排课

1. **★ [本科中英文课程简介](https://jwc.scu.edu.cn/info/1059/9722.htm)** · 教务处，2025-03。先记课程号，再查附件 1。查不到的课回综合教务系统或询问开课学院。适合比较同名课程，开课学期、先修限制和余量另查。
2. **[2026 年各学院转专业方案与接收计划](https://jwc.scu.edu.cn/info/1069/10531.htm)** · 教务处。把实施方案、接收计划和申请操作指南分开看，分别记下考核方式、名额与提交渠道。打算跨专业的同学可用它做准备清单，下一轮须重新确认。
3. **[补退选与转专业学生选课通知](https://jwc.scu.edu.cn/info/1069/10815.htm)** · 2026–27 秋季历史样本。特别读平转后补低年级必修、余量不足时如何联系学院。排课表时给补修预留时段，勿沿用旧日期。
4. **[智能机器人技术与应用微专业](https://jwc.scu.edu.cn/info/1140/10522.htm)** · 2026 简章。把建模、控制、数据分析和实践放在同一培养方案里。先核对微积分要求和两年学习负担，再从[微专业栏目](https://jwc.scu.edu.cn/xxgk/wzy.htm)找新通知。适合想试试软硬件结合的同学。

<a id="daily"></a>
### 校园日常小工具（组织仓库补查）

这些项目从[社区完整仓库列表](https://github.com/orgs/The-Brotherhood-of-SCU/repositories)补查，按实际用途收录；仅核对公开说明，未运行或测试账号权限。

| 资源 | 适用场景 | 注意 |
|---|---|---|
| ★ [SearchForPE](https://github.com/The-Brotherhood-of-SCU/SearchForPE) | 创高体育理论复习；Windows 离线题库检索，项目自述收录约 6100 题 | 题库年份、准确性与授权待核；仅用于考前练习，考试遵守规则 |
| [SCU-2ndClass-AutoScraper](https://github.com/The-Brotherhood-of-SCU/SCU-2ndClass-AutoScraper) | 整理未来若干天内的第二课堂活动，按日期寻找可参加的活动 | 需要本人授权；不分享登录凭据，实际活动以校方为准 |
| ★ [SCU-Course-Capacity-Query-Tool](https://github.com/The-Brotherhood-of-SCU/SCU-Course-Capacity-Query-Tool) | 按课程或教师查询余量、课序号和安排，仅查询 | 兼容性与数据时效需实测 |
| ★ [SCU-CLI](https://github.com/The-Brotherhood-of-SCU/SCU-CLI) | 把教务、体测、二课等校园信息以 JSON 提供给脚本与 Agent | 优先只读；写入和提交须本人授权，遵守校务规则 |
| [思政复习资料](https://github.com/The-Brotherhood-of-SCU/Morality-Review-Material) · [改革开放专题资料](https://github.com/The-Brotherhood-of-SCU/Reform-and-Opening-Material) | 按章节查阅前人整理的资料，另有 GitHub Pages 网页 | 不代表当前考试范围，具体课程、年份及许可待核 |
| [Material_Server](https://github.com/The-Brotherhood-of-SCU/Material_Server) | 学习资料库后端设计案例：课程号、文件索引、评价与存储 | 不代表当前有可用公共服务；先审查权限、隐私和授权 |

### 校园项目

| 资源 | 值得看的细节 | 最近提交 · 许可 |
|---|---|---|
| ★ [川大院系历史沿革图](https://aiiziqin.github.io/scu-history-chart/) · [源码](https://github.com/aiiziqin/scu-history-chart) | 横看同一年各院系的来源，竖看一个学院的变迁。仓库还用脚本核对来源链接，适合参考如何维护一份长期更新的导航。属民间整理。 | 2026-09 · 许可待核 |
| [本科课程论文 Typst 模板](https://github.com/The-Brotherhood-of-SCU/SCU-course-typst-template) | 先看 sample.pdf，再从 sample.typ 改题目、目录和文献。适合老师未指定格式的课。另有[毕业设计版](https://github.com/The-Brotherhood-of-SCU/SCU-typst-template)，提交前核对学院模板。 | 课程版 2026-01，毕业版 2025-05 · 均 MIT |
| [飞扬俱乐部官网源码](https://github.com/L77Doncic/FY-club) | 从社团服务介绍进入实际产品。对照[云上飞扬小程序前端](https://github.com/AN94-DEFY/foc_fe)的设备报修、问题搜索与[管理后台](https://github.com/AN94-DEFY/foc_fe_admin)的数据管理，练习拆分学生和管理员的界面。旧代码仅供参考，当前报修渠道另查。 | 官网 2026-05 · MIT，前端 2024-10 · MIT，后台 2024-10 · Apache-2.0 |
| [新生入学模拟器](https://github.com/StrayerSQH/SCU-Program-Practice) | 2023 级编程实战课程作品，把入学场景做成任务。适合大一团队讨论选题和范围，README 仍称在建，实际报到请看当年通知。 | 2024-07 · 许可待核 |

<a id="study"></a>
## 跨专业补计算机基础

**建议顺序**　先做表达式解析，再写一个小应用，遇到性能或联网问题再回来看组成原理、操作系统和网络。每次读完给自己的项目补一个能复现问题的测试。

| 资源 | 从哪一处读起 | 最近提交 · 许可 |
|---|---|---|
| ★ [scu-docs 必修笔记](https://scu-docs.jeanhua.cn/必修/) · [仓库](https://github.com/jeanhua/scu-docs) | 微机原理、操作系统、高数三门有单独笔记。用章节名对照自己的进度。站内选修页较薄，涉及评奖的说法请另查学院文件。 | 2026-01 · MIT，外链资料另计 |
| ★ [Network Docs](https://the-brotherhood-of-scu.github.io/network_docs/) · [仓库](https://github.com/The-Brotherhood-of-SCU/network_docs) | 英文分层笔记。先读 [DNS](https://the-brotherhood-of-scu.github.io/network_docs/Application%20Layer/DNS.html) 和 [HTTP](https://the-brotherhood-of-scu.github.io/network_docs/Application%20Layer/HTTP%20protocol.html)，再看可靠传输。适合边查请求边积累英文术语。 | 2026-01 · 许可待核 |
| [真值表生成器](https://truth-table.57u.tech/) · [源码](https://github.com/57UU/truth_table_generator) | 输出可粘贴到 Word、Markdown 和 LaTeX 的表格。手算一行后对照子式列，顺手学表达式解析。 | 2025-08 · LGPL-2.1 |
| [数据结构与算法分析实验](https://github.com/The-Brotherhood-of-SCU/data-structure-exp) | 57U 目录下有表达式树、编辑器和 Huffman 压缩。自己先写一个简版，再比较编辑器如何表示字符串、压缩器如何存位。 | 2025-10 · 许可待核 |
| [8086 Web 环境](https://github.com/The-Brotherhood-of-SCU/nasm) | 仓库提供容器配置和循环、回显示例。先用 loop_demo.asm 跟踪寄存器，适合摸清课上汇编环境的组成。未实测镜像构建。 | 2025-10 · 许可待核 |
| [计组五个实验](https://github.com/LeafEvans/scu-xilink-projects) | 从四位加法器、多路选择器，到数码管、IP 核和 CPU 数据通路。先画信号路径再对工程，注意依赖 Xilinx ISE 14.7。 | 2026-12 · CC BY-NC-SA 4.0 |
| [JHMG-engine](https://github.com/jeanhua/JHMG-engine) | 大一 C++ 课设，把场景、对象、输入和声音拆开。先从一个按键如何改变画面读起，再决定自己的课设需要哪些类。 | 2025-04 · MIT |
| [给 SCUers 的 Rust 学习经验](https://github.com/The-Brotherhood-of-SCU/RustLearnExperience) | 短文串起官方书、中文资料和 Rustlings。适合已经会一门语言、想先补语法再读项目的人。工具版本以当前文档为准。 | 2024-04 · 许可待核 |

<a id="reading"></a>
## 做阅读器、背单词和个人日程

这些通用项目来自不同领域。放在一起读，可以把「内容在哪里」「我学过什么」「今天该做什么」拆成三个问题。

### 原文定位与复习

- **★ [星引 Lodestar](https://github.com/LStar404/lodestar)** · 2026-11 · 许可待核。把教材 PDF 拆成带来源的笔记，区分原文引用与综合内容。[锚点加载器](https://github.com/LStar404/lodestar/blob/main/viewer/src/lib/anchor-loader.ts)合并同一轮请求，每批 200 条，最多两批并发，教材版本变化会使缓存失效。做智能伴读时可以先标完整篇，再批量取原句。
- **★ [医不帮](https://github.com/nanguaguag/yibubang)** · 2026-12 · MIT。医学刷题软件，离线保存进度，跨题库共享同题状态。[每日复习测试](https://github.com/nanguaguag/yibubang/blob/main/test/daily_review_service_test.dart)覆盖限定题库、跨库去重和翻页后才找到有效题目。迁移到生词本时，试试把「词义掌握程度」和「每次遇见的原句」分别存储。
- **[UniversalNovelReader](https://github.com/moranfanhua/UniversalNovelReader)** · 2026-11 · AGPL-3.0。[翻页进度组件](https://github.com/moranfanhua/UniversalNovelReader/blob/dev/lib/ui/book_page_progress.dart)同时带着章节、段落和偏移量。可以据此设计回归测试，换字号、改窗口宽度后再打开，是否还停在同一句？仅用有权阅读的内容测试。
- **★ [reciteone](https://github.com/JMK712/reciteone)** · 2026-05 · MIT。单页背诵工具，填空、揭示、浏览三种模式共用一组进度。[页面源码](https://github.com/JMK712/reciteone/blob/main/index.html)里搜 keydown 和 localStorage。用空格揭示、数字键自评，再观察换题库时进度怎样隔离。重要进度宜主动导出。
- **[PDFMathTranslate](https://github.com/PDFMathTranslate/PDFMathTranslate)** · 2026-12 · AGPL-3.0 · 外部延伸。沿 Silenzio 的阅读文章找到，目标是翻译科技 PDF 时保留公式、图表和布局。拿自己写的一页双栏讲义测试图注和阅读顺序，比只看纯文本样例更能发现问题。

### 排程与反馈

- **★ [iCalClassIsland](https://github.com/wjj-8283/iCalClassIsland)** · 2026-09 · GPL-3.0。把 ICS 日历放进 ClassIsland，主组件显示当天非全天事件，区分结束、当前和未来，并可切换剩余时间与倒计时。[日历服务](https://github.com/wjj-8283/iCalClassIsland/blob/main/Services/IcalService.cs)适合研究跨日缓存。需要宿主应用。
- **[Planner](https://github.com/JMK712/Planner)** · 2025-07 · 许可待核。Python / PyQt5 本地排程小工具。[调度函数](https://github.com/JMK712/Planner/blob/master/scheduler.py)展开重复任务、打乱顺序，再结合可用时段和休息设置生成计划。可以给它加一组固定输入，观察两次结果为何不同，再试着实现优先级。
- **体育理论工具的界面设计**：上文 SearchForPE 采用单一连续滚动模型，适合参考长生词列表的排版与检索交互。

<a id="agent"></a>
## Agent、MCP 与开发工具

### 从一个循环开始

| 资源 | 推荐阅读顺序与边界 | 最近提交 · 许可 |
|---|---|---|
| ★ [DevMate](https://github.com/L77Doncic/devmate) | TypeScript 编程助手。先读[错误处理设计提案](https://github.com/L77Doncic/devmate/blob/main/docs/adr/0006-error-reinjection-circuit-breaker.md)，再在[执行循环](https://github.com/L77Doncic/devmate/blob/main/src/core/loop/agent.ts)找预算、上下文压缩与熔断。区分网络重试和让模型修正工具参数这两种失败处理。 | 2026-09 · MIT |
| ★ [agent-search](https://github.com/jeanhua/agent-search) | 搜索交给 SearXNG，Go 服务负责读取网页。[正文提取](https://github.com/jeanhua/agent-search/blob/main/internal/extract/extract.go)涉及 Markdown、纯文本和长度限制。做阅读导入时先检验标题、段落和截断位置。完整搜索方案还有 SearXNG 部署成本。 | 2026-10 · 许可待核 |
| [MerryBot](https://github.com/57UU/MerryBot) | C# 插件式机器人，包含任务、技能和记忆。[记忆工具集](https://github.com/57UU/MerryBot/blob/master/plugins/Agent.MemoryToolSet.cs)通过接口访问存储，并传入会话标识。可据此推演两个会话如何隔离，完整运行依赖 NapCat。 | 2026-09 · BSD-3-Clause |
| [AniaBot-Plugins](https://github.com/AniaBot-Project/AniaBot-Plugins) | 单独的插件仓库。对照[最小示例](https://github.com/AniaBot-Project/AniaBot-Plugins/tree/main/examples/example)和元数据规范，看看插件市场如何区分展示信息与运行代码。安装会编译源码并重启，先审代码。 | 2026-11 · 许可待核 |
| [ZanaoMCP](https://github.com/jeanhua/ZanaoMCP) | 从下方 MCP 文章进入。把浏览、搜索与发帖、删除等操作放在一起看，给自己的工具画一张读写权限表。仅作接口设计案例，未登录或验证平台兼容性。 | 2026-12 · MIT |
| [dsh-tool-ai-assist](https://github.com/LStar404/dsh-tool-ai-assist) | DeepSeek Harness 的双模型插件，主执行端保留本地工具，另一个模型提供文本建议。适合研究怎样限制顾问模型接触的上下文。接外部服务前先检查发送内容与费用。 | 2026-12 · MIT |

### 写完以后，怎么知道真的变好了？

- **★ [Ship Software End to End](https://github.com/wjlfish/ship-software-end-to-end)** · 2026-10 · MIT。面向 Codex 与 Claude Code 的交付 Skill。可以单独收藏[验证矩阵](https://github.com/wjlfish/ship-software-end-to-end/blob/main/skills/ship-software-end-to-end/references/verification-matrix.md)。比如修改数据库迁移要验证旧数据和失败恢复，调整阅读页则要真实操作和检查渲染。
- **[Agent Skill Composition](https://github.com/LStar404/agent-skill-composition)** · 2026-12 · 许可待核。用固定任务、不同技能文档组合和随机种子评估成功率。[实验结果](https://github.com/LStar404/agent-skill-composition/blob/master/RESULTS.md)还分析了大量任务始终失败时，模型和轮次上限如何影响判断。先看预注册偏差说明，不宜把单个模型上的结果推广到所有 Agent。
- **[Lambda](https://github.com/jeanhua/lambda)** · 2026-12 · Apache-2.0。桌面端与 CLI 共用工具链检测逻辑和状态文件，涉及 Go、Node.js、Python 等。适合研究怎样让两个入口看到一致配置。先看检测与快照，再考虑更改本机环境。
- **[github-webhook-go](https://github.com/jeanhua/github-webhook-go)** · 2025-06 · MIT。接收推送事件、核对签名后执行配置的本地脚本。配合下文部署复盘，理解为什么调试时要保留原始请求体。未做安全审计，建议仅在隔离环境读例子。
- **[md2img-api](https://github.com/jeanhua/md2img-api)** · 2026-03 · MIT。把 Markdown 或 HTML 渲染为 PNG，可用于学习卡片导出。关注浏览器实例复用和代码高亮，测试长句换行时可直接用自写短文。别把不可信 HTML 交给有敏感权限的浏览器。

<a id="posts"></a>
## 文章精读

以下链接直达正文。按页面标注，jeanhua 个人站、Novelyear、Silenzio 的所列文章为 **CC BY 4.0**，57U 个人站、ff66ccff、oldplum 的所列文章为 **CC BY-NC-SA 4.0**。社区站文章另标。许可不自动延伸至文章引用的图片、代码和第三方材料。

### 选课、升学与第一次做项目

| 原文 | 读完能带走什么 |
|---|---|
| ★ jeanhua · [从学校到职场，实习到秋招以及心路历程](https://blog.jeanhua.cn/2026/10/25/b45866d7b595/) | 前期选修不足挤占大三时间，自己做商城时遇到的订单和售后问题后来成了面试素材。建议同时做一张学分进度表和一份项目决策记录，文中学分数字只对应个人经历。 |
| Novelyear · [回顾保研之前](https://novelyear.github.io/2025/09/25/回顾保研之前/) | 作者很早接触保研信息，却到大二下才系统了解就业。适合还没定方向时读，试着列出自己对每条路真正了解的内容和仍靠想象的部分。 |
| Novelyear · [小小的科研总结](https://novelyear.github.io/2025/04/04/小小的科研总结/) | 以 DomainBed 实验为线索，从提取 CLIP 特征、画 t-SNE 图讲起。第一次接触论文代码时，可以先跑出一张解释得清的图，再接完整框架。 |
| ★ 57U · [《不高山上》的起源](https://scubro.dev/blog/bugaoshan-dev-blog/) · 社区站，许可待核 | 从开屏广告带来的不便写到[最初的课表版本](https://github.com/The-Brotherhood-of-SCU/Bugaoshan/tree/46c3246e7dd272db2031241b40bc216258f730ef)，再谈 Flutter、学校适配范围和分发。做个人日程前先想清楚，下一学期谁来维护数据源？ |
| oldplum · [基于 ESP32-C5 的足球智能训练与健康管理系统](https://blog.oldplum.dev/2026/08/23/smartsoccer/) | 从课堂组队到软硬件分工，最值得读的是为什么不把高频传感器原始数据全部上传。做端云协同时，可以照着列出带宽、能耗和延迟预算。 |

### 做阅读器时容易碰到的三个问题

- **换行后，为什么滚不到底？** jeanhua 的[《做了一个聊天软件，记录踩的坑》](https://blog.jeanhua.cn/2024/09/29/1fd212270409/)解释了长消息还没排版时读取滚动范围的问题。把长消息换成异步出现的生词释义，测试页面能否在布局完成后准确定位。
- **双语排版为什么空了一大块？** Silenzio 的[《借助 ai 批量翻译书籍》](https://silenzio111.github.io/2026/10/14/AIbook/)展示公式保留和双语对照，指出中文译文较短时段间留白会扩大。重点看版面取舍，调用服务请遵守提供方条款，仅处理获授权文本。
- **自动生成摘要需要常驻服务吗？** Novelyear 的[《DeepSeek 评论与摘要插件》](https://novelyear.github.io/2025/04/19/AI评论与摘要/)复盘从云函数到本地脚本的取舍。[配套代码](https://github.com/novelyear/hexo-twikoo-dpsk-comment)（2025-04 · MIT）依赖 Hexo、Twikoo 与 MongoDB。可以比较每次构建都生成摘要和手动批处理的成本。

### Agent 与软件工程

- **★ jeanhua · [设计一个 QQ 机器人框架](https://blog.jeanhua.cn/2026/03/15/a263a823106b/) → [从简单的机器人到 AI Agent](https://blog.jeanhua.cn/2026/03/15/8ecad280f764/)**。前篇把消息协议、核心分发和插件分开，后篇讲工具太多时先展示分类，再发现、加载具体定义。两篇连读，能看清插件边界与模型上下文之间的关系。涉及发布操作时，还应在程序侧落实确认。
- **★ ff66ccff · [Vibe Coding 入门指南](https://ff66ccff.github.io/2026/09/08/%E9%80%9F%E6%88%90%E8%B7%AF%E7%BA%BF/)**。重点读第 5 天的 FastAPI + SQLite 截止日期管理器和第 7 天的复盘。试着解释同步数据库驱动为什么影响路由写法，再让 Agent 检查自己的解释。
- **jeanhua · [花了 4 个小时，实现了博客自动构建脚本](https://blog.jeanhua.cn/2025/05/04/36859ed8e5ea/)**。从发布产物撑大 Git 历史，追到 Nginx 父目录权限和格式化 JSON 造成的验签差异。值得练习把部署故障拆成文件访问、事件接收、构建三段。
- **57U · [做了一个真值表生成器](https://blog.57u.tech/2024/09/19/做了一个真值表生成器/)**。从作业里表格无法复制这个小麻烦出发，逐步拆成后缀表达式、语法树和子式求值。很适合用来估算一个周末小项目的范围。

### 补基础时随手查

- **ff66ccff · [CCF-CSP 算法板子](https://ff66ccff.github.io/2026/09/12/CCF-CSP%E7%AE%97%E6%B3%95%E6%9D%BF%E5%AD%90/)**。先看第 00 章，按数据量反推复杂度，选好数据类型再看 C++17 片段。适合练习时排查超时和溢出。
- **57U · [通俗易懂的 Dijkstra 算法](https://blog.57u.tech/2024/05/14/通俗易懂的Dijkstra算法/)**。用五个节点说明如何更新暂定距离。自己画一张非负权图，每轮只改一行表格，最后再写程序。
- **jeanhua · [操作系统复习笔记](https://blog.jeanhua.cn/2025/06/13/64d54ac3ea7d/)**。按王道体系梳理概念，开头就对照并发与并行。可以先用日程提醒和后台同步举例，再回到图解核对术语。

<a id="leads"></a>
## 停更旧作与待验证线索

| 判断 | 资源 | 为什么保留 |
|---|---|---|
| 明确停更 | [PinBot](https://github.com/jeanhua/PinBot) · 2025-12 · 许可待核 | 上游明确已废弃并重构为 AniaBot。结合机器人框架文章，对比早期消息处理与后来插件分层。只建议读历史实现。 |
| 兼容性待核 | [SCU_COURSE_searcher](https://github.com/The-Brotherhood-of-SCU/SCU_COURSE_searcher) · 2025-12 · 许可待核 | 课程导出脚本里能看到分页处理和 CSV 中文编码。默认分支仅见一次提交，未验证现教务页面，也不建议在教务账号下运行未审查脚本。 |
| 暂无可读实现 | [CET-6-vocabulary](https://github.com/wjj-8283/CET-6-vocabulary) · 2026-08 · 许可待核 | 简介提到 Flutter 六级背词，核验时默认分支只有 .gitignore。后续出现词库来源、实现和授权后再评估。 |

<a id="sources"></a>
## 怎样找到这些资源

### 可复查的路径

下面只记录项目和公开技术贡献。PR 编号指向实际发生合并的仓库，同名派生仓库的编号可能不同。

1. **课程资料 → 飞扬 → 学习与排程。** 从[起点账号](https://github.com/jeanhua)的 [Windows 克隆修复 #71](https://github.com/KarryRen/SCU-CS-Class-Materials/pull/71) 进入课程库。[课程补充 #80](https://github.com/KarryRen/SCU-CS-Class-Materials/pull/80) 引出 DevMate 和 FY-club。[官网提交](https://github.com/L77Doncic/FY-club/commit/516e35756428ba4494e147333e730ef7c84b6653)引到云上飞扬。再由小程序的[页面提交](https://github.com/AN94-DEFY/foc_fe/commit/b7bc2bb2e3816e555daa8f7e508ea4ba8a9cf2e1)和[请求模块提交](https://github.com/AN94-DEFY/foc_fe/commit/6c116db3c1df9484dbe06667c990ebfc5d7014e7)分别找到医不帮和交付 Skill。医不帮的[桌面文字选择修复 #51](https://github.com/nanguaguag/yibubang/pull/51)又带出 reciteone、Planner。
2. **课程库 → 笔记与博客。** [计网补充 #44](https://github.com/KarryRen/SCU-CS-Class-Materials/pull/44) 通向 Novelyear 的[文章归档](https://novelyear.github.io/archives/)和摘要脚本。[课程设计提交](https://github.com/The-Brotherhood-of-SCU/SCU-CS-Class-Materials/commit/ec7c955925172bda71b0a4dc2595c7b2aed49a7c)引到计组五实验。
3. **课表 → 通用工具。** 从[桌面焦点修复](https://github.com/The-Brotherhood-of-SCU/Bugaoshan/commit/e9b8d8ed117bf391eaea0eb3ccb3824b245dfe29)查同仓历史。[启动配置 #479](https://github.com/The-Brotherhood-of-SCU/Bugaoshan/pull/479) 引出星引、双模型插件与 Skill 实验。[修复 #188](https://github.com/The-Brotherhood-of-SCU/Bugaoshan/pull/188) 引出 iCalClassIsland。[反馈功能 #218](https://github.com/The-Brotherhood-of-SCU/Bugaoshan/pull/218) 引出小说阅读器，[活动室预约 #405](https://github.com/The-Brotherhood-of-SCU/Bugaoshan/pull/405) 引出院系图，[教室查询提交](https://github.com/The-Brotherhood-of-SCU/Bugaoshan/commit/27cec09cc1d41b955f99af1fd55ec87993fab23c)引出 ff66ccff 的算法与开发文章。这里只说明发现途径，不断言历史功能仍在当前版本。
4. **教务插件 → 个人站 → 文章引用。** 沿 [scu-plus #20](https://github.com/The-Brotherhood-of-SCU/scu-plus/pull/20) 与 [#16](https://github.com/The-Brotherhood-of-SCU/scu-plus/pull/16) 找到 57U 的工具和[友链](https://blog.57u.tech/link/)，延伸到开源社区、Silenzio 和 oldplum。从双语阅读文章再查 PDFMathTranslate。从 [jeanhua 归档](https://blog.jeanhua.cn/archives/) 的机器人与部署文章回查 MCP、插件和 Webhook 仓库。
5. **独立交叉核对。** 选课、转专业和微专业直查四川大学教务处。课程笔记中的个人判断、历年要求与当期教务规则分开处理。

### 覆盖与取舍

- 起点公开仓库页共见 25 项，其中 22 项未标 Fork，3 项为派生仓库。未标 Fork 只表示平台分类。检查公开组织入口，重点翻阅 [The Brotherhood of SCU](https://github.com/orgs/The-Brotherhood-of-SCU/repositories) 两页和 [AniaBot Project](https://github.com/orgs/AniaBot-Project/repositories)。NanoSCU 当时未见公开仓库，EpicGames 仅检查相关性。
- 按公开 PR、默认分支提交、项目文档和作者公开链接逐层回查。对照 README、源码目录、关键函数或测试，文章读正文并追查部分引用。优先放进能解决具体问题、有学习入口且可追溯的资源。低星、小体量、历史项目同样可入选。
- 截止核验日检查了正文外链的可访问性。仅做公开页面和代码静态核验，未登录校务系统、运行第三方程序、复现实验、下载网盘资料或检查每个附件。公开检索有配额和索引限制，未穷尽其他分支、所有历史贡献、私有组织或已删除内容。
- 下一轮值得补充：不同学院的通识与跨专业选课实录、可核验的课程先修关系、无障碍阅读实践，以及带明确再分发许可的离线英语词表。欢迎提供年份、学院、适用版本与一手链接。

### 许可、纠错与补充

本页只提供原创导读和指向原站的链接。项目名称、署名、文章和资料权益归各权利人。许可标记依据核验时所见仓库许可文件或网页声明，涉及字体、题库、课件、数据集和依赖时请另查具体授权。教务通知用于查阅，未假定开放许可。本页原创文字的再利用许可由发布者另行决定。

欢迎通过本仓库 **Issue 或 Pull Request** 提交更正、失效链接或收录建议。请附资源名、原始链接、一句话用途、适用学期或软件版本、许可依据与核验日期。请勿上传课程原件、未授权答案、账号凭据、含学号的截图或个人联系方式。
