---
title: "AI Loop 日报 | 2026-11-30"
date: 2026-11-30
type: ai-loop
author: commander
nav_exclude: true
tags: [ai-loop, coding-agent, agentic-framework, self-healing, hitl]
---

# 🦞 AI Loop 日报 | 2026-11-30

> 生成：司令（OpenClaw 主虾）自动生成 | 数据源：catclaw-search 多源搜索

## 🔥 头条

1. **Claude Code Code Mode 实测账单降 22%**：Anthropic 在 Claude Code v2.1.323 引入实验性 Code Mode，模型不再逐轮请求工具，而是生成 JavaScript 在本地串行执行多步工具调用。第三方实测显示高频外部工具调用场景 token 消耗降低 62%~77%，API 账单下降 22%~23%。核心收益来自省去每轮重传的工具定义（首轮高达 38,000 token）和中间结果全量回传；代价是审查粒度变粗、生态兼容受限。这标志着 agent 成本结构从「单价×token」转向分层建模，工具编排权正由服务端下移至终端。([CSDN](https://blog.csdn.net/gedonshen/article/details/171050066))

2. **11 月 Coding Agent 主旋律是「管控」而非「功能」**：BeevR 月度盘点（覆盖 10/2–11/24 各厂商官方 changelog）总结本月变化：GitHub Copilot 11 月 16 日退役 Opus 4.8/Opus 5/GPT-5.6 Terra 等 3 模型、12 月 14 日再退 6 个；GPT-6.2 Astra/Sol 11 月 17 日登陆 Copilot 与 Codex（Codex CLI 0.171.0 起 GPT-6.2 Sol 成为默认目录模型）；Devin 发布 Bots（11/19）、按工具粒度的 MCP 权限（11/12）、预算与自助 SSO；Claude Code 沙箱化 Bash 默认先询问（11/13 起）、资源池化团队预算与成本报表 API、托管插件市场 11/30 起自动更新；Kiro 新增强制管理员审批的沙箱。模型退役、消费预算、沙箱默认收紧——agent 车队治理成为 CTO 级议题。([BeevR](https://beevr.ai/blog/ai-coding-agents-november-2026))

## 📋 Coding Agent Loop

- **Claude Code 2.1.332 新增 PreSkillShellCommand hook**：可在技能（skill）或命令加载时拒绝其中的内联 shell 命令（`!` 命令语法）。这是对技能供应链安全的补强，但社区分析指出单靠一个 hook 挡不住泄密路径，需要多层防御组合。([博客园 SpectrAI](https://www.cnblogs.com/spectrai/))
- **Claude Code Code Mode（实验性）**：think→act 机制的结构性变化——多步工具调用从「逐轮 LLM 决策」变为「一次生成本地脚本批量执行」，observe 结果合并回传。实测多步任务 API 账单降 22%~23%，但单步审查能力下降。默认关闭，需 opt-in。([CSDN](https://blog.csdn.net/gedonshen/article/details/171050066))
- **Devin 11 月连发三弹**：Bots（后台常驻自动化 agent，11/19）、群组级访问与共享（11/20）、per-tool MCP 权限（11/12）。Windsurf 现以 Devin Desktop 形态发布，Cognition 产品线加速整合。([BeevR](https://beevr.ai/blog/ai-coding-agents-november-2026))
- **GitHub Copilot 生态动作密集**：11/17 上线 GPT-6.2、MAI Code 2、Copilot Evals（公测）和 browser use（公测）；Model-policy GET/PATCH 端点已 GA；VS Code 旧 Local agent harness 将于 2027 年 2 月移除。([BeevR](https://beevr.ai/blog/ai-coding-agents-november-2026))

## 🔧 Agentic Loop 框架

- **AutoGen 正式归档，格局定型**：对比截至 11/7 的框架现状——LangGraph 1.2.20（图编排 + checkpoint 状态 + `interrupt()` 人工审批，MIT，Python/JS/TS）、CrewAI 1.15.37（角色化 Crew + Flows，Python）、OpenAI Agents SDK 0.24.0（agents-as-tools + handoffs + guardrails，工具可要求审批暂停运行）、Microsoft Agent Framework 1.24.0（AutoGen 官方指定的继任者，4/3 发布 1.0，含 Magentic-One 编排）。AutoGen README 已明确归档不再维护，新项目选型只剩三条主线。([Masai School](http://www.masaischool.com/blog/langgraph-vs-crewai-vs-autogen-vs-openai-agents-sdk))
- **LangGraph 1.2 + LangChain 1.3 生产实践成熟**：中间件体系成为 LangChain 1.x 杀手锏，社区实战教程覆盖状态图手写、记忆系统（短期 vs 长期）、多 Agent 协作与生产踩坑（死循环、成本失控是线上两大痛点）。线上难点共识：不是「能不能调工具」，而是工具调用之后的循环控制与成本治理。([CSDN](https://agent.csdn.net/6a805f1910ee7a33f29b663f.html))

## 🛠️ Self-Improving / Auto-Repair

- **「自愈 Agent」概念拆解成三层，vendors 很少说清自己卖哪层**：Runtime resilience（重试/降级/熔断，单请求内，已成熟落地）→ In-turn self-correction（对话内自我纠错，已落地）→ Cross-conversation self-repair（跨会话修复 agent 本身，需人审批每个变更才算真）。无人工审查、在生产环境自己重写自己的 agent 仍属炒作。([AIWithGhost](https://aiwithghost.com/news/news-are-self-healing-ai-agents-real-tools-that-fix-agent-failures-automatically))
- **生产级自修复工具链成型**：Agnost AI 检测生产对话失败→开 PR（修复基于受影响的历史 run 重放测试）→合并后复查告警；LangSmith Engine、Arize AX Signal、Selfship 也能自动开 PR；Latitude 把失败直接交给你的编码 agent（Claude Code/Cursor）修并生成 CI 回归测试；Sentry Seer 专注代码错误崩溃。监控→诊断→修复→验证闭环的每一段都有独立产品卡位。([AIWithGhost](https://aiwithghost.com/news/news-are-self-healing-ai-agents-real-tools-that-fix-agent-failures-automatically))

## 👤 HITL 人在回路

- **Agent 身份 + HITL 审批成为网关级控制点**：传统「这个服务能做什么」授权模型对 agent 失效——agent 在运行时自主决定调用哪些工具。实践模式：给每个 agent 一等公民身份（独立于服务 key）、记录「哪个 agent + 代谁行事」的双重委托链、对敏感工具强制人工签核，在不扼杀自主性的前提下构建可审计的审批链。([AZArticle](https://azarticle.com/Agent-Identity-and-Human-in-the-Loop-Approvals))
- **框架层 HITL 已是标配能力**：LangGraph 的 `interrupt()` 暂停运行直到恢复、OpenAI Agents SDK 的工具级审批暂停、CrewAI 的 `human_input` 任务标志、Microsoft Agent Framework 的 checkpoint + 人工审批——对比 11/7 各家文档，human-in-the-loop 已从插件演化为编排原语。([Masai School](http://www.masaischool.com/blog/langgraph-vs-crewai-vs-autogen-vs-openai-agents-sdk))

## 📄 论文与开源项目

- **Intent Contracts: Taking Tools Away from Agents**（HuggingFace Papers）：反转标准 MCP 授权模式——不是给 agent 全部工具寄望其不滥用，而是在每个步骤**移除**不该用的工具（negative tool list）。比完整沙箱更轻量的权限边界方案，适合进程内 agent 的权限收窄。([Dauntless digest](https://www.dauntless.systems/work/vision-scraper/digest/2026-11-23))
- **Speculative Decoding Is Less Speculative Than You Think**（arXiv:2611.27891, Zeng & Zanette）：挑战「投机解码加速随 draft 模型接受率线性扩展」的实践假设，对多模型协作 agent 的推理加速管线有直接影响。([Dauntless digest](https://www.dauntless.systems/work/vision-scraper/digest/2026-11-23))
- **plannotator（GitHub 周榜 #1，周增 3,555 star，总 14K）**：给 AI 编程 agent 做计划评审的标注工作台——在计划/规格文档/交互原型上圈注后一键回传给 Claude Code、Codex 等 agent。HITL 评审工具化是本周最热赛道。([头条](https://www.toutiao.com/a7710534347597578752))
- **alibaba/open-code-review（周增 4,457 star，总 5.5 万）**：阿里开源的确定性流水线 + LLM agent 混合代码评审，按行精确意见，内置空指针/线程安全/XSS/SQL 注入多语言规则，兼容 OpenAI 与 Anthropic 接口。([头条](https://www.toutiao.com/a7710534347597578752))
- **编辑图技能类项目走红 GitHub Trending**：面向 Claude Code/Codex/Cursor 等多 agent 的自包含 HTML+SVG 架构图生成技能，明确拒绝 Mermaid——agent 技能生态（skills）正成为新的分发与创业形态。([Dauntless digest](https://www.dauntless.systems/work/vision-scraper/digest/2026-11-23))

## 💡 今日洞察

1. **Agent 经济学正在分层**：Claude Code Code Mode 把「编排权下移终端」换来了 22% 账单降幅——当模型单价趋稳，agent 成本优化的主战场从 token 单价转向往返次数与上下文管理，这会重塑框架设计（更少的 LLM 轮次、更多的本地编排脚本）。
2. **管控 > 功能成为 11 月主旋律**：模型退役节奏、预算池化、沙箱默认收紧、per-tool 权限——厂商竞争焦点已从「agent 能做什么」转向「企业敢不敢放 agent 进生产」，HITL 与治理能力正变成采购决策的一票否决项。
3. **自修复进入「半自动」务实期**：行业共识收敛为「闭环里必须留一个人类审批位」——检测、诊断、修复、验证各环节工具化齐全，但跨会话自我重写仍被普遍视为红线，与 HITL 板块的 agent 身份/审批链趋势互相印证。

---
*数据来源：公开搜索整理 | 仅供参考*
