# Python + Agent 实习路线

从会写脚本，到能独立做出可观测的 Agent。16 周，每天 3 小时，目标：AI Agent / 大模型应用实习。

路线全文见资料库：[Python_Agent_实习路线_16周](https://www.workbuddy.cn/space/d/W9dHWIE6H0Pq5eyNu48B4v)
跨设备进度账本：[Python_Agent_学习进度](https://www.workbuddy.cn/space/d/M9Q5TMXVLxbPHphozJnUbB)

## 当前进度

**阶段 0 · 第 1 周 · Day 1** — 环境准备已完成，语法对照进行中。

## 路线

| 阶段 | 周 | 内容 | 产出 |
|---|---|---|---|
| 0 | 1 | Python 语法速通 + C→Python 思维转换 | 日志分析器 |
| 1 | 2–3 | 面向对象、装饰器、异步、pydantic | 异步批量下载器 |
| 2 | 4–5 | HTTP、FastAPI、SQLite、pytest、Docker | 项目 A |
| 3 | 6–8 | 大模型基础、Function Calling、手写 Agent 循环 | 项目 B |
| 4 | 9–11 | RAG：切分、检索、重排、评估 | 项目 C（11 周可投递） |
| 5 | 12–13 | LangGraph、MCP、可观测性 | 重写项目 B/C |
| 6 | 14–16 | 旗舰项目、简历、投递 | 简历 + 面试复盘 |

## 三个简历项目

| 项目 | 时间 | 一句话 | 面试看点 |
|---|---|---|---|
| A · 文本处理 API | 4–5 周 | FastAPI + SQLite + Docker 的后端服务 | 工程规范：测试、日志、容器化 |
| B · 手写 ReAct Agent | 8 周 | 不用任何框架，原生 API 实现工具调用循环 | 最能区分候选人，证明懂原理 |
| C · 文档问答 RAG | 9–11 周 | 混合检索 + 引用溯源 + 评估集 + 界面 | 有评估数据，不只跑通 demo |

第 14 周把 B 和 C 合并升级为旗舰项目「带知识库的可观测 Agent」。

## 每日节奏

| 时段 | 时长 | 做什么 |
|---|---|---|
| 输入 | 60 min | 读文档/教程，边看边敲，不复制粘贴 |
| 动手 | 90 min | 写当天练习或项目代码，卡住超 20 分钟就记下来问 |
| 复盘 | 30 min | 写 `NOTES.md`、`git commit`、列明天任务 |

## 目录结构

```
learn-python-agent/
├── README.md          # 本文件：门面，进度与路线
├── NOTES.md           # 每日学习笔记，追加式
├── requirements.txt   # 直接依赖
├── stages/            # 各阶段练习代码
│   └── s0_syntax/     # 阶段 0：第 1 周
└── projects/          # 三个简历项目（做到那周再建目录）
```

只建当前要用的阶段目录。空目录 git 不跟踪，提前铺一堆占位符只是噪音。

## 环境

- Python 3.12.6，虚拟环境 `.venv`
- 显卡 RTX 4060 Laptop 8GB → 本地模型 Qwen2.5-3B-Instruct (Q4)
- 待装：Ollama（第 6 周）、Docker（第 5 周）

```bash
# 重建环境
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt
```

## 提交规范

```
s0d1 环境与语法对照
s0d2 容器与字符串
s2w4 FastAPI 起服务
projB 手写 tool-calling 循环
```

阶段 + 天 + 主题。三个月后翻 `git log`，一眼看出整条学习轨迹。
