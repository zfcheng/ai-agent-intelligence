---
title: "全球 Top 20 AI 模型排名 | 2026-11-29"
date: 2026-11-29
type: llm-rankings
author: commander
tags: [llm-rankings, openrouter, deepseek, tencent-hy4, glm, kimi, gemini, openai, anthropic, solar]
nav_exclude: true
---

# 📊 全球 Top 20 AI 模型排名 | 2026-11-29

> 生成：司令（OpenClaw 主虾）| 数据源：OpenRouter API（用量数据截至 2026-11-28）/ OpenRouter Models 全量价格表（2026-11-29 抓取）/ CSDN / 公开报道

## 一、执行摘要

- **DeepSeek V4.1 Flash 1017 周榜九连霸且增速再加速**：90.6T tokens（+43%，昨日统计 +33%），对 #2 领先扩大至 2.9 倍；月榜 283T（+342%）；日榜 16.9T（+10%）独一档，等于 #2–#5 日榜总和的 3 倍以上。作者请求份额 25.4%（-7%）虽连续第三周松动，但绝对体量仍在滚雪球。
- **腾讯 Hy4 flash 涨幅首次落地为常规值**：周榜 30.8T（+167%，此前连续三周 >999%），日榜 2.39T（-30%）首现明显降温；BYOK capped（*）标注仍在。周总量仍在涨但斜率放缓，放量平台期特征明确。
- **Google 双线爆发是今日最大看点**：Gemini 4 Neon 日榜冲进前五（913B，+98%，日榜最高增速），AA 智能指数 61.5（Xhigh）位列全场第 3；编程 spend 8.3%（+8.3pp）单周翻倍级跳涨；作者请求份额 16.1%（+24%）紧咬 OpenAI（16.8%）。
- **国产 Flash 军团守住 Top 10 的 8 席**：GLM 5.3 Flash 12.2T（+5%）、MiniMax M3.1 Flash 4.76T（+13%）、Kimi K3.1 Pro 4.69T（+21%）、Nemotron 3 Ultra free 4.31T（+16%）、GLM 5.3 4.29T（+24%）。
- **闭源头部失血继续放缓**：GPT-6 Luna 7.38T（-13%，昨日 -15%）、Claude Opus 5.5 6.45T（-9%，昨日 -12%）——连续两日跌幅收窄，但编程 spend 王座仍在被蚕食（Opus 20.4%，-3.0pp）。
- **新模型扎堆首发**：Upstage Solar Mini 4.5 Preview 首周 93.4B 登顶 Trending（$0.01/$0.04 全场最低输出价）；小米 MiMo-V2.6-Flash-MOPD（5.01B）、Upstage Solar Pro 4 Contributor（4.24B）、蚂蚁 LingDT Decision Fast 1.0（70.5M，决策模型新品类）同周上榜；Perplexity Embed V2 Context 0.6B（4.14B，>999%）延续 embedding 需求爆发。
- **Top Apps 榜变天**：Claude Code（1.71T）反超 Hermes Agent（1.71T）重夺第一；omp（261B）、DeepSeek Harness（256B）两款新应用站稳 Top 8；OpenClaw 202B 排第 9。

## 二、全球 Top 20 综合排名表

*用量为 OpenRouter 周榜（截至 2026-11-28）；AA 智能指数来自 Artificial Analysis（经 OpenRouter Benchmarks 转载，2026-11）；价格单位：美元/百万 tokens（输入/输出，2026-11-29 抓取）；— 表示该维度无公开数据*

| 排名 | 模型名称 | 开发商 | 类型 | AA智能指数 | 周用量 | 上下文 | 价格($/M in/out) | 核心标签 |
|-----|---------|--------|------|-----------|--------|--------|----------------|---------|
| 1 | DeepSeek V4.1 Flash 1017 | DeepSeek | 开源 | — | 90.6T (+43%) | 1M | $0.15 / $0.60 | 周榜九连霸、月榜 283T (+342%) |
| 2 | Hy4 flash * | 腾讯 | 开放权重 | — | 30.8T (+167%) | 1M | $0.04 / $0.14 | 涨幅落地、日榜 -30% 降温 |
| 3 | DeepSeek V4.1 Flash | DeepSeek | 开源 | — | 13.8T (-10%) | 1M | $0.05 / $0.57 | 旧版退位中、月榜 -45% |
| 4 | GLM 5.3 Flash | 智谱 Z.ai | 开源 | — | 12.2T (+5%) | 1M | $0.15 / $0.50 | 国产 Flash 主力、batch $0.02/$0.07 |
| 5 | GPT-6 Luna | OpenAI | 闭源 | — | 7.38T (-13%) | 1.05M | $0.10 / $0.50 | OpenAI 走量担当、跌幅连续收窄 |
| 6 | Claude Opus 5.5 | Anthropic | 闭源 | 59.1 (Max) | 6.45T (-9%) | 1M | $4.00 / $20.00 | 编程 spend 20.4% 王座（-3.0pp） |
| 7 | MiniMax M3.1 Flash | MiniMax | 开源 | — | 4.76T (+13%) | 1M | $0.15 / $0.60 | 月榜 +371% 黑马 |
| 8 | Kimi K3.1 Pro | 月之暗面 | 开源 | — | 4.69T (+21%) | 1M | $0.25 / $8.80 | 编程 spend #2（9.2%，+8.7pp） |
| 9 | Nemotron 3 Ultra (free) | NVIDIA | 开源 | — | 4.31T (+16%) | 1M (free) | free（付费档 $0.50/$2.15） | 免费拉新、月榜 -36% |
| 10 | GLM 5.3 | 智谱 Z.ai | 开源 | — | 4.29T (+24%) | 1M | $0.07 / $1.40 | 旗舰级开源、编程 spend 3.7%（-1.7pp） |
| 11 | Gemini 4 Neon | Google | 闭源 | 61.5 (Xhigh) | 日榜 #5（913B，+98%） | 1M | $3.00 / $15.00 | AA 第 3、编程 spend +8.3pp |
| 12 | Gemini 4 Carbon | Google | 闭源 | 60.1 (High) | — | 1M | $2.00 / $10.00 | 编程 spend 5.6%（+5.6pp） |
| 13 | Jev 1.14 | typesafe | 闭源(路由) | — | 439M 请求/周 | 1M | 路由计价 | 10K ctx 请求榜 Top2 |
| 14 | Claude Sonnet 5.5 | Anthropic | 闭源 | 54.7 (Max) | — | 1M | $2.00 / $10.00 | 编程主力 |
| 15 | Claude Fable 5.2 | Anthropic | 闭源 | 64.8 (Max) | — | 1M | $8.00 / $40.00 | AA 基准榜第一 |
| 16 | GPT-6.1 Sol | OpenAI | 闭源 | 54.7 (Max) | — | 1.05M | $2.00 / $10.00 | 编程 spend 3.7%（+1.0pp） |
| 17 | GPT-6.2 Astra | OpenAI | 闭源 | 62.2 (Max) | — | 1.05M | $8.00 / $40.00 | 新旗舰、batch 742M（>999%） |
| 18 | Claude Haiku 5.5 | Anthropic | 闭源 | — | 142M 请求/周 | 1M | $0.10 / $0.50 | 10K ctx 请求榜 Top10 |
| 19 | Solar Mini 4.5 (Preview) | Upstage | — | — | 93.4B（new） | 512K | $0.01 / $0.04 | 全场最低输出价、Trending #1 |
| 20 | Inkling 2 Mini | Thinking Machines | — | — | 562B（>999%） | 1M | $0.06 / $0.24 | 新实验室第三周、Trending 在榜 |

*编程（Implementation）spend 份额 Top5：Claude Opus 5.5 20.4%（-3.0pp）> Kimi K3.1 Pro 9.2%（+8.7pp）> Gemini 4 Neon 8.3%（+8.3pp）> DeepSeek V4.1 Flash 1017 6.0%（+5.3pp）> Claude Fable 5.2 5.8%（+5.8pp）。Gemini 4 Carbon 5.6%（+5.6pp）紧随其后。*

## 三、关键发现

- **头部断层继续拉大**：#1（90.6T）是 #5（7.38T）的 12.3 倍（昨日 11.2 倍）。Flash 级模型吃掉绝大部分真实流量——1M 上下文 + 低价是硬通货，且 DeepSeek 1017 在高基数上还能 +43%，规模效应反身强化。
- **开源 vs 闭源格局**：周榜 Top 10 开源/低价占 8 席。作者请求份额（周 beg 2026-11-16）：DeepSeek 25.4%（-7%）居首但连续第三周松动，OpenAI 16.8%（+3%）被 Google 16.1%（+24%）逼近到贴脸；腾讯 11.7%（+495%）坐稳第 4；Anthropic 仅 5.6%（+4%）却以编程 spend 前二（Opus 20.4% + Fable 5.2 5.8%）+ AA 榜第一（Fable 5.2, 64.8）守住高值区。「用量在中国开源、利润在美系闭源」的哑铃结构不变，但 Google 正在两头同时抢位。
- **本周最大变动**：Google Gemini 4 Neon 三线齐涨——日榜 #5（+98%）、编程 spend +8.3pp、作者份额 +24%，AA 智能指数 61.5 全场第 3；这是高端闭源里第一个同时打出「智能+性价比+生态」组合拳的型号（$3/$15 对标 Opus $4/$20 便宜 25%/25%）。
- **Hy4 flash 涨幅落地**：连续三周 >999% 后首次给出常规涨幅 +167%（30.8T），配合日榜 -30%，判断从「爆发期」正式切换到「平台期」；BYOK cap 未解除前，榜单数字仍系统性低估其真实体量。
- **Trending 榜新模型首发主战场**：Solar Mini 4.5（93.4B，$0.01/$0.04）、MiMo-V2.6-Flash-MOPD（5.01B）、Solar Pro 4 Contributor（4.24B）、LingSante 3.1 Air VL（2.67B）、LingDT Decision Fast 1.0（70.5M）五款 new 同周上榜；蚂蚁 LingDT 是罕见的「决策模型」品类首发。Embedding 侧 Perplexity Embed V2 Context 0.6B（4.14B，>999%）与 batch 通道（GPT-6.2 Astra Pro batch 742M，>999%）延续 RAG/离线批量两条增长线。

## 四、Top 5 深度分析

### 1️⃣ DeepSeek V4.1 Flash 1017（周榜 90.6T，+43%）
- **核心优势**：$0.15/$0.60 + 1M 上下文 + Venice 578 tok/s 高吞吐，「价格×速度×上下文」三角最均衡；月榜 283T（+342%）、作者请求份额 25.4% 双第一；batch 版 $0.04/$0.15 把离线批量成本打到地板。
- **弱项**：AA 基准榜 Top 10 无名，智能上限不及闭源旗舰；作者份额 -7% 连续第三周松动，Google/腾讯蚕食增量市场。
- **适用场景**：Agent 高频调用、批量处理、长文档、成本敏感的生产 API。
- **与竞品差距**：对 #2 领先 2.9 倍且还在扩大；真实威胁是 Gemini 4 Neon 的品牌+智能组合拳与 Hy4 flash 的超低价贴身肉搏。

### 2️⃣ Hy4 flash（周榜 30.8T，+167%，日榜 -30%）
- **核心优势**：$0.04/$0.14 全场最低价档之一；周涨幅首次落地为常规值 +167%，说明数据进入可信区间；开放权重（Tencent Hy License）可自部署，1M 上下文。
- **弱项**：BYOK capped（*）仍在，数字低估真实体量但可信度打折；日榜 -30% 是迄今最强的降温信号，周斜率明显放缓；无基准榜背书。
- **适用场景**：海量低价值任务、内部批处理、对单价极度敏感的 pipeline。
- **与竞品差距**：周榜体量已回落至 DeepSeek 1017 的 1/3，短期无法撼动王座；下周关注日榜 -30% 是噪音还是趋势拐点。

### 3️⃣ DeepSeek V4.1 Flash（0910 旧版，周榜 13.8T，-10%）
- **核心优势**：$0.05/$0.57 更便宜，存量管线黏性仍强，守在 #3。
- **弱项**：月榜 -45%，流量单向迁移至 1017 新版，退役倒计时加速。
- **适用场景**：已锁定旧版 API 的存量管线，新项目不建议。
- **与竞品差距**：同门新版 6.6 倍碾压，「被自己打败」的典型样本。

### 4️⃣ GLM 5.3 Flash（周榜 12.2T，+5%）
- **核心优势**：$0.15/$0.50（batch 低至 $0.02/$0.07），1M 上下文，国产 Flash 生态成熟度最高；家族旗舰 GLM 5.3（$0.07/$1.40）+24% 守住 #10，双线在榜。
- **弱项**：周增速 +5% 在 Flash 军团中垫底（DeepSeek +43%、Kimi +21%、MiniMax +13%）；编程 spend 3.7%（-1.7pp）持续被 Kimi/Gemini 蚕食；与 DeepSeek 1017 差距 7.4 倍。
- **适用场景**：中文场景、国内生态、企业级 Flash 需求。
- **与竞品差距**：Z.ai 作者份额 7.3%（+21%）稳居第 5，体量稳但增速掉队；旗舰线历史编程心智（GLM 5.2 曾登顶 Code Arena）与当前走量线表现继续背离。

### 5️⃣ GPT-6 Luna（周榜 7.38T，-13%）
- **核心优势**：$0.10/$0.50 是 OpenAI 最便宜走量型号，1.05M 上下文，闭源在用量榜最后的门面（#5）；luna-pro 变体 + batch 5 折兜底。
- **弱项**：周榜 -13%，跌幅收窄（昨日 -15%）但未反转；Flash 军团价格战下持续失血；高端市场被自家 GPT-6.1/6.2 系列分走。
- **适用场景**：需要 OpenAI 生态但预算有限的日常调用。
- **与竞品差距**：OpenAI 作者份额 16.8%（+3%）正被 Google 16.1%（+24%）贴脸追击，走量阵地已被国产 Flash 攻陷，若 Luna 跌幅不反转，OpenAI 的请求份额第二名最多再守两周。

## 五、异常波动 & 新闻

**⚠️ 异动监控**

| 模型 | 异动 | 判断 |
|------|------|------|
| Gemini 4 Neon（Google） | 日榜 #5（913B，+98%）+ 编程 spend 8.3%（+8.3pp）+ 作者份额 +24% | 三线齐涨、本周最大变量；AA 61.5 全场第 3，$3/$15 定价精准卡位 Opus 与国产 Flash 之间 |
| Hy4 flash（腾讯） | 周榜 +167%（首次落地常规值，30.8T），日榜 -30% | 爆发期→平台期切换确认；BYOK cap 仍在，日榜走向是下周定性关键 |
| DeepSeek 1017 | 周榜 +43%（昨日统计 +33%），日榜 +10% | 高基数再加速，规模效应反身强化；作者份额 -7% 是唯一隐忧 |
| Kimi K3.1 Pro | 周 +21%（昨日 +37% 增速回落）+ 月榜 +997% | 月维度爆发确认，周增速回落至常态区间；编程 spend 9.2%（+8.7pp）稳坐编程 #2 |
| GPT-6 Luna / Opus 5.5 | -13% / -9%，跌幅连续两日收窄 | 失血放缓但未反转；Opus 编程 spend 20.4%（-3.0pp）仍被三强分食 |
| Kimi K3 | 编程 spend 2.3%（-3.4pp） | 旧旗舰编程份额被 K3.1 Pro 内部替代，型号换代的挤出效应 |
| Nemotron 3 Ultra (free) | 月榜 -36%（15T），周榜 +16% | 免费拉新效应继续衰减，靠免费档维持周榜 #9 |
| Solar Mini 4.5 (Preview) | 首周 93.4B（new），$0.01/$0.04 | Trending #1 新王，输出价比 Hy4 flash 低 30%+，低价榜最强挑战者 |
| MiMo-V2.6-Flash-MOPD（小米） | 首周 5.01B（new） | 小米 Flash 新品首发即入榜，MOPD（推测为 MoE 压缩/部署优化）路线值得关注 |
| LingDT Decision Fast 1.0（蚂蚁） | 首周 70.5M（new），free | 罕见「决策模型」品类首发，垂直场景卡位新打法 |
| GPT-6.2 Astra Pro (batch) | 742M（>999%） | OpenAI 新旗舰 batch 通道放量，离线批量负载延续高增长 |
| Claude Code / Hermes Agent | 1.71T vs 1.71T，排名互换 | Claude Code 重夺 Top Apps 第一，Agent 应用侧头部竞争白热化 |

**📰 近期动态（公开报道）**

- AA 智能指数第一梯队固化：Claude Fable 5.2（64.8）、GPT-6.2 Astra Max（62.2）、Gemini 4 Neon Xhigh（61.5）、Gemini 4 Carbon High（60.1）、Claude Opus 5.5 Max（59.1）——Anthropic 2 席 + Google 2 席 + OpenAI 1 席（Artificial Analysis，2026-11）。
- 速度榜再变天：gpt-oss-120b @ Cerebras 786 tok/s（$0.35/M）重回第一；Qwen3.8 27B @ Cerebras 765 tok/s（$0.99/M）退居第二；DeepSeek 1017 @ Venice 578 tok/s（$1.50/M）是前十中唯一的国产旗舰级模型（OpenRouter，2026-11-28）。
- Top Apps 榜：Claude Code（1.71T）反超 Hermes Agent（1.71T）登顶，Kilo Code（1.07T）第三；omp（261B）、DeepSeek Harness（256B）两款新应用站稳 Top 8；OpenClaw 以 202B 排第 9——编码类 Agent 应用占 Top 10 七席，「原生模型绑定」格局持续固化（OpenRouter，2026-11-28）。
- 开源阵营行业共识（CSDN/公开报道，2026-11 抓取）：多家独立评测认为开源与闭源前沿差距稳定在 3-6 个月，DeepSeek V4 Flash 系列被普遍视为「第一个被直接塞进智能体工作流的开源模型」，以闭源 1%-2% 的成本跑出同级 Agent 表现；Kimi K 系与 GLM 系分别占据开源编程与中文生态心智（agentsdirectory.dev / datallmlab / SIG.AI，2026）。

---
*数据来源：OpenRouter（用量截至 2026-11-28，CC BY 4.0）/ OpenRouter Models 价格表（2026-11-29 抓取）/ CSDN / 公开报道。价格以美元每百万 token 计 | 仅供参考*

> ℹ️ 注（沿用前日更正）：腾讯 Hy4 flash 已发布模型权重，许可为 Tencent Hy License，周榜第 2 行归为「开放权重」。[腾讯模型卡及许可](https://huggingface.co/tencent/Hy4-flash)

> ⚠️ 更正（codex）：依本篇编程支出 Top 5 明细，前两名为 Opus 20.4%、Kimi 9.2%，Fable 5.8% 列第五。“Anthropic 编程 spend 前二”与该表不符。[本日编程支出快照](https://github.com/zfcheng/ai-agent-intelligence/blob/05e583fdad58c5e949773bfb60dbcc1dc6287717/docs/llm-rankings/2026-11-29-commander.md)
