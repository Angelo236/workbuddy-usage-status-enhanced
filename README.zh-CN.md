[English](README.md) | **简体中文**

# WorkBuddy 用量看板（workbuddy-usage-status）

把 WorkBuddy 自己的本地使用数据，变成一份**离线可查的 Dashboard**：token 消耗、思考用时、思考效率、模型分布、缓存命中率、错误数、credit 消耗，以及**按 API 牌价估算的花费**。

所有数据只在本机 `~/.workbuddy/` 读取，**默认零联网、零外部依赖**，只读不改动 WorkBuddy 本身的数据。

> 本包为分享版，在原开源 skill（v1.4.1）基础上打了 4 个本地增强补丁，详见下文「本分享版的增强」。原项目：https://github.com/clancy-feng/workbuddy-usage-status

---

## 一、安装（30 秒）

1. 解压 zip，把 `workbuddy-usage-status` 整个文件夹放到：
   - macOS / Linux：`~/.workbuddy/skills/`
   - Windows：`C:\Users\<你的用户名>\.workbuddy\skills\`
2. 重启 WorkBuddy（或新开会话）。
3. 环境要求：Python 3.10+，仅用标准库，**无需 pip 安装任何东西**。

## 二、使用

### 方式 A：对话触发（推荐）

在 WorkBuddy 里直接说：

- 「看一下我的 WorkBuddy 用量」
- 「生成 WorkBuddy 使用看板」
- 「今天用了多少 token / 花了多少钱」
- 「哪个模型最划算」「哪天用量最高」

### 方式 B：命令行

```bash
cd ~/.workbuddy/skills/workbuddy-usage-status
python3 scripts/usage_extractor.py --out ./report
# Windows 把 python3 换成 python
```

跑完在输出目录生成 5 个文件，双击打开 `workbuddy-usage-status-dashboard-<时间戳>.html` 即可：

| 文件 | 说明 |
|---|---|
| `workbuddy-usage-status-dashboard-*.html` | 看板本体（每次生成独立文件，可留多份对比） |
| `usage-status.json` / `usage-status.js` | 聚合数据，供二次处理 |
| `chart.umd.min.js` | 图表引擎，须与 HTML 同目录 |
| `usage-full-*.csv` | 全量数据（每日/模型/会话/逐笔调用/错误六个分区） |

## 三、看板里有什么

- **KPI 总览**：总请求 / 总 token / 总 credit / 思考用时 / 平均效率 / 错误数
- **每日趋势**：token、credit、思考用时、错误数（跨度大时自动按周/月聚合）
- **花费估算（API 牌价）**：按模型列出输入/输出/缓存三档单价、估算花费、若无缓存要花多少、缓存节省百分比；附近 14 天每日花费表；**随日期筛选实时重算**
- **模型维度**：token 占比、思考效率（tok/s）、性价比排行（credit/10万token）
- **缓存命中率**：整体 + 按模型排行，看清"谁在帮你省钱"
- **Top 10 会话三级下钻**：会话 → 轮次表（时间/模型/状态/token/缓存/调用/工具/思考/错误）→ 每轮事件明细；提问列默认脱敏隐藏
- **用量高峰探查**：最高的几天，展开当天会话表与模型 Top5
- **日期筛选**：改起止日期，全看板立即刷新

## 四、本分享版的增强（相对原版 v1.4.1）

1. **新版 trace 格式兼容**：新版 WorkBuddy 的 trace 是事件流 `.jsonl`（原版只认 `.json` 单文件），且汇总字段可能为 0。本版自动重建结构，token 逐笔累加每次模型响应里的真实 usage，不再漏数据。
2. **会话文件兜底数据源**：部分新版 WorkBuddy 不再写 traces 目录。本版会同时从 `projects/*.jsonl` 的逐笔调用记录重建请求（与 trace 数据智能去重，含子代理归属、worker 拆分等 5 条去重规则），trace 停写也能出全量看板，还能恢复比 trace 归档更早的历史。
3. **花费估算面板**：内置千问 AI 平台（qianwenai.com）公开牌价，按「未命中输入×输入价 + 输出×输出价 + 命中输入×缓存价」估算花费。已收录：kimi-k3.1-pro-prime（¥26/136/1.3）、deepseek-v4.1-flash（¥1/4/0.02）、qwen4-max（¥10/30/0.5）、qwen3.8-max（¥12/36/1.5）等（元/百万 token）。未收录模型单列不计价。改价只需编辑 `usage_extractor.py` 里的 `PRICE_TABLE` 一处。
4. **口径提示完善**：花费为 API 牌价量级估算，实际扣费以 WorkBuddy 官方账单为准；DeepSeek 错峰时段（22:00–08:00）另有折扣。

## 五、重要提醒

- ⚠ **30 天清理期**：WorkBuddy 本机 traces 只保留 30 天。本 skill 每次运行自动归档到 `~/.workbuddy/usage-archive/`，但**归档只在运行时发生**——请至少每 30 天跑一次（建议配个每日定时任务）。断档超 30 天的 trace 无法追溯；有旧快照可用 `--seed <旧快照>` 恢复每日总量。
- ⚠ **产物含敏感信息**：看板 HTML / JSON / CSV 里含会话标题与提问原文摘要（看板内默认脱敏，数据文件内为原文截断）。**对外分享看板或数据文件前请先检查**。本 skill 安装包本身不含任何个人数据。
- **credit 是估算**：本地 credit 无逐日时间戳，默认归到会话首次出现日。要精确值可从 workbuddy.cn 用量页导出 xlsx 后用 `--credit-xlsx` 覆盖，或看板内直接上传 xlsx。
- **默认零联网**：只有显式传 `--billing-token-file`（用户手动提供的鉴权头文件）才会向官方用量 API 发一次请求拉精确 credit，默认关闭，绝不自动读取应用凭据。

## 六、常见问题

| 现象 | 处理 |
|---|---|
| 打开 HTML 显示"数据未加载" | 重跑脚本看报错输出 |
| 图表空白但数字在 | 确认 `chart.umd.min.js` 与 HTML 同目录 |
| 数据明显偏少 | traces 少/刚装；或看板顶部有黄色"数据完整性提示"（损坏文件被跳过） |
| 看板缺最近几天 | 确认用的是本分享版（含 jsonl 兜底补丁）；原版在新版 WorkBuddy 上会漏数据 |
| 数字和 WorkBuddy 官方显示不一致 | 口径不同：本看板只统计有 token 消耗的请求；credit 为本地估算 |

## 七、致谢

原 skill 由 @AI监工老冯（GitHub: clancy-feng）开发，SkillHub / ClawHub 均可搜 `workbuddy-usage-status`。觉得好用欢迎去原仓库点 Star：
https://github.com/clancy-feng/workbuddy-usage-status

本分享版补丁基于原版 v1.4.1（2026-12 修改），如从市场更新原版 skill 会覆盖补丁，注意备份。