# EcomRisk Guard

基于 **FastAPI + 规则引擎 + LangGraph AI Agent** 实现的电商交易风控与智能分析系统，覆盖实时风险评估、动态规则配置、案件审核流转、黑名单前置拦截以及自然语言风控问答。

## 系统架构

```mermaid
graph TB
    UI["Web 控制台 (Jinja2 + Bootstrap 5 + Chart.js)"] --> API["FastAPI REST & 页面路由"]
    API --> Pipe["事件处理管道 (实体校验 / 黑名单拦截)"]
    Pipe --> Decision["决策引擎 (加权评分 + 一票否决)"]
    Decision --> Feature["特征工程 (25 维 SQL 实时聚合)"]
    Decision --> Rule["规则引擎 (JSON 嵌套条件求值与校验)"]
    API --> Case["案件管理 / 用户画像 / 黑名单服务"]
    API --> Agent["AI 风控助手 (DeepAgents / LangGraph)"]
    Agent --> Tools["8 个风控与数据分析工具"]
    Feature --> DB[(MySQL: 17 张业务表 + 7 张风控表)]
    Rule --> DB
    Case --> DB
    Tools --> DB
```

## 核心特性

- **25 维实时风控特征**：按用户行为（14 维）、订单交易（8 维）、收货地址（3 维）自动聚合，并基于字段前缀自动归档实体特征快照，详见 [规则特征与运算符手册](docs/rule_features.md)。
- **数据驱动 JSON 规则引擎**：支持 `>`, `>=`, `<`, `<=`, `==`, `!=`, `in`, `not_in`, `between` 与任意深度嵌套的 `and` / `or` 逻辑组合；支持接口写入前的结构与运算符预校验，预置 24 条覆盖 6 大电商风控场景的规则。
- **分级评分与闭环审核**：采用最高分叠加多规则命中加分及极高风险一票否决策略，输出“通过 / 标记 / 人工审核 / 拒绝”四档决策；高风险记录自动建案并支持从案件一键回填参数重做检查与黑名单联动。
- **AI 风控分析助手**：基于 LangGraph / DeepAgents 挂载 8 个业务与分析工具（实时核查、案件检索、用户画像、黑名单管理、统计概览、趋势分析、规则命中评估、只读 SQL 统计），内置会话 LRU 上限与历史消息窗口截断。

## 项目结构

```text
ecom-risk-guard/
├── app/
│   ├── agent/          # AI Agent 对话编排与 8 个风控分析工具
│   ├── engine/         # 特征工程、JSON 规则引擎与决策评分模块
│   ├── service/        # 事件处理管道、实体校验、案件与黑名单服务
│   ├── api.py          # FastAPI 页面与 REST 接口路由
│   ├── config.py       # Pydantic Settings 全局配置
│   ├── database.py     # SQLAlchemy 引擎与 Session 依赖注入
│   ├── models.py       # 业务表与风控表 ORM 模型
│   └── schemas.py      # 请求/响应 Pydantic 模型
├── docs/
│   └── rule_features.md
├── scripts/            # 数据库初始化与模拟数据生成脚本
├── sql/                # MySQL 表结构 DDL 与预置数据脚本
├── static/
├── templates/          # Jinja2 + Bootstrap 5 控制台页面
├── tests/              # Pytest 单元测试与接口测试
├── .env.example
├── .gitignore
├── LICENSE
├── pytest.ini
├── README.md
├── requirements.txt
└── run.py
```

## 快速开始

### 1. 环境准备

- Python 3.10+
- MySQL 8.0+

```bash
pip install -r requirements.txt
cp .env.example .env
# 编辑 .env，填写本地 MySQL 连接信息及兼容 OpenAI 协议的大模型 API Key
```

### 2. 初始化数据库

```bash
# 创建数据库、表结构并导入预置业务测试数据与 24 条风控规则
python scripts/init_db.py

# 可选：生成跨天模拟风控评估记录，用于展示仪表盘趋势图
python scripts/gen_risk_data_with_dates.py --days 7 --per-day 15
```

### 3. 启动服务与运行测试

```bash
# 启动 Web 服务 (默认 http://localhost:8000)
python run.py

# 运行测试套件（需提前初始化 TEST_DB_NAME 对应的测试库）
pytest
```

## 技术栈

- **后端**：FastAPI, Pydantic v2, SQLAlchemy 2.0, PyMySQL, Uvicorn
- **Agent**：LangChain, LangGraph, DeepAgents
- **前端**：Jinja2, Bootstrap 5, Chart.js
- **测试**：Pytest, HTTPX

## License

MIT
