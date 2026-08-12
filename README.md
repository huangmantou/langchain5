<div align="center">

# 多 Agent 电商推荐与营销系统 · Python 版

**基于 FastAPI + LangGraph + Supervisor 模式的多 Agent 电商推荐与营销系统**

[![Python](https://img.shields.io/badge/Python-3.12+-blue)](https://www.python.org/)
&nbsp;
[![FastAPI](https://img.shields.io/badge/FastAPI-0.141-green)](https://fastapi.tiangolo.com/)
&nbsp;
[![LangChain](https://img.shields.io/badge/LangChain-1.3-orange)](https://www.langchain.com/)
&nbsp;
[![LangGraph](https://img.shields.io/badge/LangGraph-1.2-lightgrey)](https://github.com/langchain-ai/langgraph)
&nbsp;
[![License](https://img.shields.io/badge/License-MIT-yellow)](../LICENSE)

</div>

---

## 项目简介

这是一个面向电商场景的多 Agent 协同系统，由 **用户画像、商品推荐、营销文案、库存决策** 四个专业 Agent 组成。系统通过 `Supervisor` 编排器并行调度 Agent，并将各 Agent 的结果聚合为个性化推荐响应，同时支持 A/B 测试、指标采集和 LangGraph 状态图编排。

## 技术架构

```
用户请求 (POST /api/v1/recommend)
      │
      ▼
┌──────────────────────────────────────────┐
│              Supervisor 编排器            │
│                                          │
│   Phase 1 并行执行                        │
│  ┌────────────────┐  ┌────────────────┐  │
│  │  用户画像 Agent  │  │  商品召回 Agent  │  │
│  └───────┬────────┘  └───────┬────────┘  │
│          │                   │           │
│   Phase 2 并行执行                        │
│  ┌────────────────┐  ┌────────────────┐  │
│  │  LLM 重排 Agent │  │  库存决策 Agent  │  │
│  └───────┬────────┘  └───────┬────────┘  │
│          │                   │           │
│   Phase 3 串行执行                        │
│  ┌────────────────┐                     │
│  │  营销文案 Agent  │                     │
│  └────────────────┘                     │
└──────────────┬───────────────────────────┘
               │
      ┌────────┼────────┐
      ▼        ▼        ▼
┌──────────┐ ┌────────┐ ┌────────────┐
│ 商品过滤  │ │ A/B 实验│ │  指标采集   │
└──────────┘ └────────┘ └────────────┘
```

### 核心特性

| 特性 | 说明 |
|---|---|
| **Supervisor 模式** | 集中编排四个专业 Agent，采用并行分发 + 结果聚合 |
| **LLM 用户画像** | 基于行为数据生成用户分群、偏好类目、价格区间和 RFM 分 |
| **LLM 商品重排** | 召回候选商品后，根据用户画像进行个性化重排 |
| **库存决策** | 校验商品库存、剔除缺货商品、生成补货预警和限购策略 |
| **个性化文案** | 根据用户分群动态切换 Prompt 模板，并调用 LLM 生成营销文案 |
| **A/B 测试** | 用户 ID 哈希分桶 + Thompson Sampling 动态流量分配 |
| **LangGraph 编排** | 提供状态图版本，支持节点化流程编排 |
| **前端页面** | 静态 HTML 页面，输入参数即可查看推荐结果与 Agent 状态 |

### 技术栈

| 类别 | 技术 |
|---|---|
| LLM | 通义千问 qwen3-max（DashScope OpenAI 兼容接口） |
| Agent 框架 | LangChain + LangGraph |
| 后端 | FastAPI + Uvicorn |
| 数据模型 | Pydantic + pydantic-settings |
| 特征存储 | Redis（预留） |
| 向量数据库 | Milvus（预留） |
| 业务数据库 | SQLite / SQLAlchemy |
| 前端 | HTML + CSS + JavaScript |
| 日志 | structlog |
| 指标 | prometheus-client |

### 环境要求

- **Python** ≥ 3.12
- **DashScope API Key**（阿里云百炼）

### 配置 API Key

在项目根目录 `.env` 文件中配置：

```bash
ECOM_LLM_API_KEY=你的API_Key
ECOM_LLM_BASE_URL=https://dashscope.aliyuncs.com/compatible-mode/v1
ECOM_LLM_MODEL=qwen3-max
```

启动时通过 `pydantic-settings` 自动加载，无需手动设置环境变量。

### 安装依赖

```bash
pip install -r requirements.txt
```

国内环境可使用清华镜像：

```bash
pip install -r requirements.txt -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 启动应用

```bash
python main.py
```

浏览器打开 http://localhost:8000/

### 验证运行

启动后可在前端页面输入以下参数测试：

- 用户 ID：`u_test_001`
- 场景：`homepage`
- 推荐数量：`5`

也可以直接调用 API：

```json
{
  "user_id": "u_test_001",
  "scene": "homepage",
  "num_items": 5
}
```

## 项目结构

```
python/
├── agents/                         # 四个专业 Agent
│   ├── base_agent.py               #   Agent 基类（重试 / 超时 / 降级）
│   ├── user_profile_agent.py       #   用户画像 Agent
│   ├── product_rec_agent.py        #   商品推荐 Agent
│   ├── marketing_copy_agent.py     #   营销文案 Agent
│   └── inventory_agent.py          #   库存决策 Agent
├── orchestrator/                   # 编排层
│   ├── supervisor.py               #   Supervisor 编排器
│   └── graph.py                    #   LangGraph 状态图
├── services/                       # 服务层
│   ├── ab_test.py                  #   A/B 测试引擎
│   ├── feature_store.py            #   Redis 实时特征存储
│   └── metrics.py                  #   指标采集
├── models/
│   └── schemas.py                  # Pydantic 数据模型
├── config/
│   └── settings.py                 # 环境变量配置
├── static/
│   └── index.html                  # 前端页面
├── tests/
│   └── test_ab_test.py             # A/B 测试单元测试
├── main.py                         # FastAPI 应用入口
├── requirements.txt
├── .env.example
└── README.md
```

## 配置说明

项目通过 `.env` 文件统一管理配置，配置项定义在 `config/settings.py`：

| 配置项 | 说明 |
|---|---|
| `ECOM_LLM_API_KEY` | LLM API Key |
| `ECOM_LLM_BASE_URL` | OpenAI 兼容接口地址 |
| `ECOM_LLM_MODEL` | 模型名称 |
| `ECOM_REDIS_URL` | Redis 连接地址 |
| `ECOM_MILVUS_HOST` | Milvus 服务地址 |
| `ECOM_DATABASE_URL` | 数据库连接地址 |
| `ECOM_AB_TEST_ENABLED` | 是否启用 A/B 测试 |

## API 接口

| 方法 | 路径 | 说明 |
|---|---|---|
| `POST` | `/api/v1/recommend` | 获取个性化推荐 |
| `POST` | `/api/v1/recommend/graph` | LangGraph 状态图推荐 |
| `GET` | `/api/v1/experiments` | 查看 A/B 实验状态 |
| `POST` | `/api/v1/experiments/{id}/outcome` | 记录实验结果 |
| `GET` | `/api/v1/metrics` | 查看系统监控指标 |
| `GET` | `/health` | 健康检查 |

---
