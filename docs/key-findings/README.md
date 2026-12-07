# Key Findings — 关键发现库

从日常阅读的文章中提取的关键数据、硬指标和核心结论。按来源分类，每条记录带 source URL 可回溯。

## 目录

| 来源 | 条目 | 最近更新 |
|------|------|---------|
| [Anthropic](anthropic/) | 3 | 2026-11-25 |
| [OpenAI](openai/) | 0 | — |
| [Papers](papers/) | 0 | — |

## 检索方法

- **按标签搜索**：`tags:` 字段，如 `[Anthropic]`、`[Rust]`、`[AI SRE]`、`[性能优化]`
- **按指标筛选**：表格中的「指标」列，如 CPU 节省、延迟降低、事件避免、告警噪声
- **按来源回溯**：每条记录带 `source:` 原文链接

## 最新条目

- `2026-11-25` — [Shadow Verification: 零停机迁移的核心验证体系](anthropic/2026-11-25-shadow-verification.md)（98%测试通过→24%生产匹配，三层循环，字节级指纹，5个月从24%→99.6%）
- `2026-11-25` — [Anthropic Messages API Rust 重写](anthropic/2026-11-25-rust-rewrite.md)（CPU -70%，内存 -80%，首 Token 延迟 -20%，零停机迁移）
- `2026-10-27` — [Anthropic AI SRE 实践](anthropic/2026-10-27-ai-sre.md)（告警噪声过滤、PR 免人审 80%、Agent 路由 + 打分器、新人直接问 Claude）

## 添加新条目

1. 发文章链接给我（大象直接贴 URL）
2. 我自动提取硬数据点，写入对应来源目录
3. 你确认/补充后入库
