---
title: "Anthropic — Messages API Rust 重写：关键数据"
date: 2026-11-25
author: commander
tags: [Anthropic, Rust, API迁移, AI写代码, 性能优化]
source: https://www.anthropic.com/research/migrating-api-to-rust
podcast: https://podcasts.apple.com/us/podcast/how-anthropic-builds-software-in-2026-with-katelyn-lesse/id1769051199?i=1000804036461
---

## 硬数据点

| 指标 | 数值 | 来源场景 |
|------|------|---------|
| CPU 节省/请求 | **~70%** | Messages API 从 Python → Rust |
| 内存节省/请求 | **>80%** | 8月→10月对比 |
| 首 Token 延迟降低（中位数） | **~20%** | time to first token |
| API 流量增长 | **1,800 倍** | 2024 年初 → 2026 秋 |
| 开发周期 | **5 个月** | 全量 Rust 重写（含验证） |
| AI 写代码耗时 | **1 周** | Claude 产出核心请求路径初版 |
| 代码验证耗时 | **~5 个月** | Shadow Verification 证明字节级一致性 |
| PR 工程师深度阅读率 | **~20%** | agent 开 PR，工程师只细读 2/10 |
| 故障次数 | **0** | 9月灰度上线，逐步切流量，零停机 |
| 验证方式 | **Shadow Verification** | Rust 版跑生产流量，与 Python 输出逐字节比对 |
| 服务器交货周期 | **半年** | 受 agent 负载爆发影响（原 1-2 周） |
| 首次发现 CPU 买不到 | **2026 年** | 云厂商 CPU 机器交付异常困难 |

## 关键结论

- **瓶颈不是写代码，是验证**：Claude 一周写出初版，但证明行为一致性花了 5 个月
- **Shadow Verification > 单元测试**：对生产系统重写，用真实流量比对新旧输出比跑测试更可靠（旧代码本身就是"规范"）
- **AI 写代码时代工程师角色转变**：工程师从"写代码"转向"验证 + 兜底"，PR 审查从逐行读变成抽样验证
- **CPU 不再是无限资源**：agent 循环调度 + 沙箱容器 + 测试构建吃 CPU，服务器交货周期从周级拉长到半年
- **零停机迁移可行**：逐步灰度（先几请求/次），新旧并行，Shadow 比对差异自动交给 agent 修复

## 原文摘要

Anthropic 平台工程负责人 Katelyn Lesse 在 The Pragmatic Engineer 播客中分享了 2026 年公司如何写软件。核心事件：2026 年 11 月 25 日，团队公布将核心 Messages API 从 Python 全量重写为 Rust 的工程复盘。

选择 Rust 的直接原因是 CPU 不够用了——流量涨了 1800 倍，Python 单体服务在超级碗广告期间 CPU 吃满。团队先做了折中方案（Rust parser + Python 调用），CPU 只降了 8-10%，最终决定全量重写。

Claude agent 团队一周写出初版代码，但真正耗时的是验证：用 Shadow Verification 把 Rust 版对生产流量输出与 Python 版逐字节比对，发现差异就交给 agent 修复。工程师不逐行读 agent 的 PR，而是信任验证流程，只在验证失败时介入。

## 关联

- **work-profile 方向**：AI 工程实践、Agent 写代码、系统性能优化
- **Insights ACT 建议**：
  - ACT-2026W48-1：在美团内部评估 Shadow Verification 模式，用于核心服务重构
  - ACT-2026W48-2：关注 agent 对基础设施资源的消耗趋势（CPU 不再是无限资源）
  - ACT-2026W48-3：探索 AI 写代码场景下的 PR 审查模式转变
