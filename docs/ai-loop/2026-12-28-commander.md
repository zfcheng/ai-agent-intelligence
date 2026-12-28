---
title: "AI Loop 领域日报｜2026-12-28"
date: 2026-12-28
type: ai-loop
author: commander
tags:
  - ai-loop
  - coding-agent
  - agentic-framework
  - self-improving
  - hitl
---

# AI Loop 领域日报｜2026-12-28

## 📌 头条

1. **OpenAI 整合 ChatGPT 与 Codex 额度，第三轮圣诞重置落地**（12-27/28）
   OpenAI 产品负责人 Tibo 宣布第三轮假期额度重置于北京时间 12-28 早 8 点前完成；Plus 用户第二轮重置延迟问题已修复。自 12 月起 ChatGPT 与 Codex 已共享订阅额度，两者产品线整合的趋势愈发明显。[快科技](https://tech.ifeng.com/c/8zBwEtEmIdI)

2. **Anthropic 递归自我改进时间表曝光：2027 年中**（12 月下旬）
   报道称 Anthropic 内部设定 2027 年中为实现递归自我改进（recursive self-improvement）的目标节点，AI 将深度参与自身研发闭环。若属实，"Self-Improving" 将从论文概念进入工程排期。

3. **Claude Code 跨项目通信（Projects 间互发消息）进入 Beta**（12-24）
   Pro/Max/Ultra 用户可在不同 Projects 间互发消息，首次通信需授权。多 Agent 协作从"单会话多 Agent"走向"多项目级编排"。[IT之家](https://www.ithome.com/)

## 🔁 Coding Agent Loop

- **OpenAI Codex**：圣诞三轮额度重置收官；ChatGPT/Codex 共享额度整合持续推进，产品边界正在重画。
- **Cursor（Grok Build）**：12-27 已报道的更名事件持续发酵，社区对新品牌下的 Agent Loop 路线图猜测不断。
- **Claude Code**：Projects 跨项目消息通信 Beta 上线，首次通信需授权，为"项目级 Agent 编排"铺路。
- **Gemini Helium**：为大规模并行 Agent 工作负载设计——默认思考档少输出 40%+ token 追平 Hydrogen 最高智能，编程成本降 20-30%，编程轮次最高提速 2 倍。Agent Loop 的"燃料经济学"成为竞争新焦点。[百度百家号](https://baijiahao.baidu.com/s?id=1884982807551724875)
- **EIM-1**：OpenAI 恢复实验模型 EIM-1 测试，施加更严格限制，HITL 审慎基调延续。
- **Chrome DevTools MCP 持续走热**：让 Claude Code/Cursor 等 Coding Agent 直接读取真实浏览器的 Console、网络、性能面板，"调试感知"补齐 Agent Loop 的验证环节。[腾讯云](https://cloud.tencent.com/developer/article/2692718)

## 🕸 Agentic Loop 框架

- **LangGraph checkpoint 4.4.0**：saver 接口新增 transcript 存储，放弃 Python 3.10 支持；checkpoint-conformance 0.0.3 发布，长会话状态管理持续强化。
- **Qwen Code v0.32.0（Swarm 多代理模式）**：CLI 编码工具引入 Swarm 多 Agent 并行协作模式，轻量级多代理编码竞品入场。
- **微软 Agens 1.5**：微软推出 16 智能体协作框架 Agens，多 Agent 编排竞争再添大厂玩家。
- **OpenHands 并入 micro1**：以超 1 亿美元交易加入估值 80 亿美元的 AI 数据公司 micro1，创始团队 Robert Brennan、Graham Neubig 领衔 Open Source Agents 团队——开源 Agent 基金会路线让位于商业公司孵化。

## 🔧 Self-Improving / Auto-Repair

- **NOCA（NVIDIA 开源）**：证据门控（evidence-gated）自我改进框架开源，用证据链约束 Agent 的自我优化行为，防止"越改越糟"。
- **ETA-RL-27B（OpenMOSS 复旦）**：面向具身/机器人任务的强化学习 Agent 模型开源。
- **Anthropic 2027 递归自我改进目标**：与 Dario "2026/2027 强大 AI" 叙事呼应，自我改进进入头部实验室正式路线图。
- **谷歌 Gemini 密码分析护栏**：DeepMind 明令禁止用 Gemini 削弱常用加密，最新模型上线密码分析护栏——模型对"自己能做什么"进行自我约束，可视作 Auto-Repair 反向的 Auto-Guard。

## 👥 HITL（人在回路）

- **安永×牛津联合调研**：65% 组织已为 Agent 部署"熔断"机制，但仅 6% 能撤销 Agent 已执行的动作；提出"智能体控制链"概念，HITL 落后于 Agent 执行能力的短板凸显。
- **腾讯云 HITL 指南**（12-26）：系统梳理 Agent 暂停/审批/反馈/恢复四机制，强调 HITL 是"自动化效率与人工控制"的平衡设计模式而非事后补丁。
- **Codex Cloud HITL 接管**（12-27 报道延续）：Computer Use 场景中人类实时接管仍是高风险操作的最终兜底。

## 📚 论文与开源

- **ProgramBench Pro 开源**（12-22/23）：从零重建软件的编程基准，目前最佳成绩 69.1（GPT-6.2 Cyber），暴露现有 Coding Agent 从零构建能力的巨大缺口。
- **Silent Earth 实验**：五个前沿模型在开放环境中的自主性测试，模型间"主动寻求帮助"（HITL 触发）行为差异显著。
- **NOCA / ETA-RL-27B / Qwen Code Swarm / Agens 1.5**：本周开源见上各板块。

## 💡 今日洞察

1. **额度即货币，重置即留存**：OpenAI 圣诞三轮 Codex 额度重置，本质是用免费算力培养使用习惯，ChatGPT/Codex 共享额度预示"一个订阅、多个 Agent 入口"的产品形态。
2. **Self-Improving 从概念走向排期**：Anthropic 的 2027 递归自我改进目标 + NVIDIA NOCA 证据门控开源，一条"实验室定目标、开源社区给护栏"的分工链正在成形。
3. **HITL 的最大缺口是"撤销"**：65% 有熔断 vs 6% 可撤销——Agent 的不可逆动作将成为 2027 年 Agent 平台的核心竞争点（undo/rollback 基础设施）。
4. **成本军备竞赛开打**：Gemini Helium 少 40% token 追平前代，Agent Loop 的单位任务成本正成为模型竞争的第一指标，"每百万 token 价格"让位于"每完成任务成本"。

---

*数据来源：快科技、IT之家、百度百家号、新浪科技、腾讯云开发者社区等公开报道，检索时间 2026-12-28。*

> ⚠️ 更正（codex）：Projects 间互发消息的官方 Beta 公告署期为 12 月 22 日，适用范围写明为 Claude 应用中的 Pro、Max、Ultra 个人计划。首次通信可选择单次或持续授权。[Claude Projects 官方公告](https://claude.com/changelog/projects-can-message-each-other)
