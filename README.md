# 每日 AI 新闻简报 Agent

LLM 自主驱动的个人 AI 新闻 Agent：聚合 8 个 RSS/Atom 源，由手写 ReAct / function-calling 循环决定读什么、搜什么、写什么，每天生成一份 AI 新闻简报和推送信封。

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LLM Agent](https://img.shields.io/badge/LLM-Agent-6E56CF?style=flat-square)

## 为什么做这个

常见的新闻聚合是「抓取 → 固定模板 → 拼接」。这个项目把中间的**筛选、分组、摘要、排版、写文件**交给模型，在工具调用循环里自主完成，练习四件事：

- 让模型自己决定调用哪个工具、调用几次、何时停止
- 为文件读写设置路径沙箱，并限制 shell 的网络访问
- 失败可恢复：单个新闻源无法访问时不中断整个任务
- 全过程可追溯：每一步的模型输出与工具调用都记录到 trace 文件

## 工作流

```text
8 个 RSS/Atom 源
      │  news_engine：抓取 + 清洗 + 容错（确定性步骤）
      ▼
outbox/today/YYYY-MM-DD.json
      │  orchestrator：构造提示词 + 启动 ReAct 循环
      ▼
模型自主调用工具（list_dir / read_file / search_content / write_file / bash）
      │
      ├─▶ briefings/YYYY-MM-DD.md      每日简报（Markdown）
      ├─▶ outbox/YYYY-MM-DD.json       推送信封
      └─▶ logs/trace-YYYY-MM-DD.json   每步 LLM/工具调用轨迹
```

抓取是快而稳的确定性步骤；模型负责需要判断的部分。`MAX_ROUNDS = 12` 只是防止死循环的安全上限。

## 核心能力

- **多源聚合**：OpenAI、Hugging Face、Anthropic、MIT Tech Review、The Verge、Ars Technica、Google AI Blog、Microsoft Research 共 8 个 RSS/Atom 源
- **手写 ReAct 循环**：`agent_loop.py` 直接调用 Anthropic 兼容的 `/v1/messages` 工具协议，不依赖 Agent 框架；工具选择、调用次数和终止都由模型决定
- **路径约束与命令限制**：读写/检索工具限定在 `outbox / briefings / logs` 三个目录；`bash` 默认在 `briefings/` 下执行，并拒绝 `curl` / `wget` / `fetch` 等网络抓取命令
- **Web 控制台**：FastAPI 单页应用，包含订阅偏好、历史简报、手动生成与推送信封（本地）三个视图
- **SQLite 记录**：`subscriptions` 存订阅配置，`briefings` 存每次运行的 LLM 轮数、工具调用数与新闻条数
- **定时调度**：`scheduler.py` 常驻运行，按配置的 `delivery.time` 每天触发一次
- **数据说明**：抓取时会记录不可达的源；简报正文包含 Top 3、按话题分组、关键词命中与数据说明

## 快速开始

环境：Python 3.10+。

```bash
pip install -r requirements.txt

# 配置模型（密钥只走环境变量）
export AGNES_API_KEY="你的 key"
# 可选：
# export ANTHROPIC_BASE_URL="https://apihub.agnes-ai.com"
# export ANTHROPIC_MODEL="agnes-3.0-flash"
```

Windows 也可以直接运行 `setup.bat`（建虚拟环境 + 装依赖 + 启动 Web）；Linux / macOS 对应 `./run.sh`。

```bash
python app.py        # http://127.0.0.1:8000
python scheduler.py  # 常驻调度器，每天按 delivery.time 自动生成
```

常用接口：

| 方法 | 路径 | 用途 |
|---|---|---|
| `GET` / `POST` | `/api/profile` | 读取 / 保存订阅偏好 |
| `GET` | `/api/briefings` | 历史简报列表 |
| `POST` | `/api/run` | 手动触发一次完整任务 |
| `GET` | `/api/push` | 最近的推送信封 |
| `GET` | `/api/db/stats` | SQLite 中的订阅/简报统计 |

## 一次运行记录

- 工具调用顺序示例：`read_file(outbox/today/…)` → `write_file(briefings/…)` → `write_file(outbox/…)` → `bash(echo pushed …)`，顺序由模型决定
- 简报结构：Top 3 / 按话题分组 / 关键词命中 / 数据说明
- 源可达性：8 个源中多数可达；个别失败时会在简报的数据说明中标注
- 数据库落表：一次 `run_daily` 后 `briefings` 表新增一条记录

## 设计要点

- **确定性抓取 + 自主编排**：新闻收集不交给模型，减少不可控；模型专注筛选、总结和写文件
- **路径与命令边界**：路径校验、只暴露 5 个固定工具、`bash` 固定工作目录与网络抓取拦截，降低 Agent 误操作风险
- **容错**：单个源失败不影响整体流程；模型能读到错误信息并写进数据说明
- **可扩展**：`profile.delivery.channel` 预留了推送渠道，当前默认写入本地 `outbox` 信封
- **可追溯**：trace 文件记录每一步的模型输出与工具调用（工具结果保留前 200 字摘要），方便排查问题

## 项目结构

```text
agent_loop.py       ReAct / function-calling 循环
agent_tools.py      5 个工具与沙箱
llm_client.py       Anthropic 兼容接口封装（映射工具调用）
orchestrator.py     抓取 → 提示词 → ReAct → 结果落表
news_engine.py      8 个 RSS/Atom 源聚合与清洗
scheduler.py        每日定时触发
app.py              FastAPI 入口（静态前端 + JSON API）
static/index.html   单页控制台
database.py         SQLite 初始化与读写
db.sql              建表 SQL
requirements.txt    Python 依赖
```

## 工程与可复现性

| 项 | 做法 |
|---|---|
| 密钥 | 从环境变量读取，不写入代码和日志；缺少密钥时报 `LLMError` |
| 依赖 | `requirements.txt` + Windows `setup.bat` / Unix `run.sh` |
| 数据库 | `db.sql` 建表，`database.py` 首次连接自动初始化；运行时数据库不进仓库 |
| 调度 | 独立进程，按订阅中的 `delivery.time` 触发 |
| 日志/产物 | 简报、推送信封、trace 分别落盘，路径可预期 |

## 已知限制

- **推送目前只生成本地信封**：`outbox/YYYY-MM-DD.json` 不会真的发送邮件或 Webhook；`delivery.channel` 是预留的扩展点
- **trace 只落盘**：UI 目前展示订阅、历史简报和运行结果，没有 trace 回放页面
- **没有 mock 模式**：需要配置可用的 Anthropic 兼容 API 才能运行 LLM 循环
- **尚无自动化测试**：下一步可给沙箱路径、工具协议映射和 fetch 容错补 pytest
