# hermes-mem2skill 实现方案

## 架构概览

分两层设计，与 Hermes 完全解耦：

```
┌─────────────────────────────────────────────────┐
│  Hermes Agent                                   │
│  ┌───────────────────────────────────────────┐  │
│  │  适配层 (Adapter Layer)                    │  │
│  │  plugins/memory/mem2skill/                │  │
│  │  ├── __init__.py    Mem2SkillProvider     │  │
│  │  ├── plugin.yaml                          │  │
│  │  └── mapping.py     Hermes事件 → mem2skill │  │
│  └──────────────┬────────────────────────────┘  │
└─────────────────┼───────────────────────────────┘
                  │ import
┌─────────────────┼───────────────────────────────┐
│  ┌──────────────▼────────────────────────────┐  │
│  │  记忆组件层 (Memory Component Layer)       │  │
│  │  mem2skill/                               │  │
│  │  ├── types.py        核心数据结构         │  │
│  │  ├── storage.py      LanceDB + 图谱存储    │  │
│  │  ├── processor.py    事件链构建 + 检索     │  │
│  │  ├── embedding.py    Qwen3-Embedding-0.6B │  │
│  │  ├── graph.py        知识图谱操作          │  │
│  │  └── logger.py       JSON Lines 日志      │  │
│  └───────────────────────────────────────────┘  │
│  纯 Python，零 Hermes 依赖                       │
└─────────────────────────────────────────────────┘
```

---

## 环境

- **Python**: 3.12
- **包管理**: uv
- **Embedding 模型**: [Qwen/Qwen3-Embedding-0.6B](https://www.modelscope.cn/models/Qwen/Qwen3-Embedding-0.6B) (ModelScope)

```toml
# pyproject.toml
[project]
name = "mem2skill"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "lancedb>=0.17",
    "modelscope>=1.22",
    "numpy>=2.0",
    "pyarrow>=18",
]

[tool.uv]
dev-dependencies = [
    "pytest>=8",
    "pytest-asyncio>=0.24",
]
```

---

## 记忆组件层 (mem2skill/)

纯 Python 模块，不依赖 Hermes。可独立测试、独立部署。

### 目录结构

```
mem2skill/
├── __init__.py
├── types.py          # 核心类型定义
├── embedding.py      # Qwen3-Embedding-0.6B 向量化服务
├── storage.py        # LanceDB 向量存储 + 图谱文件持久化
├── processor.py      # 事件链构建 + 检索调度
├── graph.py          # 知识图谱构造、匹配、融合
└── logger.py         # JSON Lines 日志
```

### types.py — 核心类型

```python
from dataclasses import dataclass, field
from typing import Literal
import numpy as np

@dataclass
class MEvent:
    """单个事件节点"""
    type: Literal["user_query", "tool_call", "ai_response", "error"]
    content: str
    metadata: dict  # toolName, parameters, result, success, duration, timestamp

@dataclass
class EventChain:
    """一次完整的 Query→Plan→ToolCalls→Response 过程"""
    id: str                          # UUID
    task_id: str                     # 来自事件 taskId / runId
    timestamp: float
    user_intent: str                 # 用户原始输入
    events: list[MEvent] = field(default_factory=list)
    tool_sequence: list[str] = field(default_factory=list)
    outcome: Literal["success", "failure", "partial"] = "partial"
    embedding: np.ndarray | None = None  # 向量 (LanceDB ANN 检索)

@dataclass
class GraphNode:
    id: str
    type: Literal["Intent", "Action", "Context", "Outcome"]
    label: str
    properties: dict = field(default_factory=dict)

@dataclass
class GraphRelationship:
    from_node: str                  # 起始节点 id
    to_node: str                    # 目标节点 id
    type: Literal["TRIGGERS", "REQUIRES", "LEADS_TO", "RESULTS_IN"]
    properties: dict = field(default_factory=dict)

@dataclass
class RetrievalResult:
    chain: EventChain
    score: float                     # 0~1, 越高越相似

@dataclass
class StorageConfig:
    lance_db_path: str              # LanceDB 数据目录
    graph_log_path: str             # 知识图谱文件路径
```

### embedding.py — Qwen3-Embedding-0.6B 向量化

```python
class EmbeddingService:
    """基于 Qwen/Qwen3-Embedding-0.6B 的文本向量化服务。

    从 ModelScope 下载模型，本地推理。首次初始化时自动下载。
    """

    def __init__(self, device: str = "cpu"): ...
    async def initialize(self) -> None:
        """加载模型。首次调用从 ModelScope 下载权重到本地缓存。"""
    async def embed(self, text: str | list[str]) -> np.ndarray:
        """单条或批量文本 → 向量。返回 shape (dim,) 或 (batch, dim)。"""
    async def embed_query(self, query: str) -> np.ndarray:
        """查询专用，可能与文档使用不同 prompt 前缀。"""
    @property
    def dim(self) -> int:
        """向量维度 (Qwen3-Embedding-0.6B: 1024)。"""
```

### storage.py — 存储层

```python
class Storage:
    """LanceDB 向量检索 + 本地图谱文件持久化。"""

    def __init__(self, config: StorageConfig): ...
    async def initialize(self) -> None:
        """连接 LanceDB，加载已有表到内存。"""
    async def close(self) -> None: ...

    # ---- 事件链 ----
    async def save_event_chain(self, chain: EventChain) -> None:
        """保存到 LanceDB 表 event_chains。
        字段: id, task_id, user_intent, tool_sequence(JSON),
               outcome, timestamp, chain_json, vector(FixedSizeList<1024>)
        """

    async def search_similar(
        self, embedding: np.ndarray, top_k: int = 5
    ) -> list[RetrievalResult]:
        """ANN 向量检索。score = 1 / (1 + _distance)。"""

    # ---- 知识图谱 ----
    async def save_graph(
        self,
        chain_id: str,
        nodes: list[GraphNode],
        rels: list[GraphRelationship],
    ) -> None: ...

    async def query_by_intent(self, intent_label: str) -> list[GraphNode]:
        """按意图标签模糊查询 Intent 节点。"""
```

### processor.py — 核心处理器

```python
class Processor:
    """管理活跃事件链 (active_chains: dict[str, EventChain])。

    既是事件链构建器，也是检索调度器。上层（适配层或测试）按序喂入事件即可。
    """

    def __init__(self, config: StorageConfig): ...
    async def initialize(self) -> None:
        """初始化 Storage + EmbeddingService。"""
    async def close(self) -> None: ...

    # --- 事件入口 ---
    async def on_message_received(self, event: dict) -> list[RetrievalResult]:
        """message_received 事件。
        1. 提取文本 → embedding → LanceDB 检索 top-k
        2. 有上一次评价时：LLM 打分 → 更新旧链 → 图谱对齐
        3. 新建当前 taskId 的 EventChain
        返回: 相似事件链列表（用于生成指导 Prompt）。
        """

    def on_reply_dispatch(self, event: dict) -> None:
        """reply_dispatch / agent_plan：获取或创建 EventChain。"""

    def on_before_tool_call(self, event: dict) -> None:
        """before_tool_call：追加 tool_call 事件，更新 tool_sequence。"""

    def on_after_tool_call(self, event: dict) -> None:
        """after_tool_call：回填最近一次同名 tool_call 的 result/success/duration。"""

    async def on_agent_end(self, event: dict) -> None:
        """agent_end：
        1. toolCallId 关联 tool_call ↔ tool_result，视为一个节点
        2. 字符串匹配发现依赖关系 → 建图谱边
        3. LLM 分析 thinking → 打分 outcome → save_event_chain → 清理 active_chains
        """

    async def on_llm_output(self, event: dict) -> None:
        """llm_output：
        1. LLM 打分 outcome
        2. 生成问题向量摘要 → save_event_chain
        3. 构建 Intent→Action→Outcome 图谱 → save_graph
        4. 图谱匹配融合
        5. 清理 active_chains
        """

    # --- 对外查询 ---
    async def retrieve(self, query: str, top_k: int = 5) -> list[RetrievalResult]:
        """给定查询文本，返回相关历史链（便捷方法）。"""

    def get_active_chain(self, task_id: str) -> EventChain | None: ...
```

### graph.py — 知识图谱

```python
class KnowledgeGraph:
    """内存知识图谱 + 持久化到 JSON 文件。

    支持：
    - 节点/关系增删
    - 子图匹配 (Intent 节点 → 关联子图)
    - 图谱对齐/融合 (两个相似链的共性提取)
    """

    def add_node(self, node: GraphNode) -> None: ...
    def add_relationship(self, rel: GraphRelationship) -> None: ...
    def query_intent(self, label: str) -> list[GraphNode]: ...
    def get_subgraph(self, intent_id: str) -> tuple[list[GraphNode], list[GraphRelationship]]: ...

    @staticmethod
    def align(
        g1: "KnowledgeGraph", g2: "KnowledgeGraph"
    ) -> list[GraphNode]:
        """两个图谱对齐：提取共性 Intent/Action 节点作为长期记忆。"""

    def to_dict(self) -> dict: ...
    @classmethod
    def from_dict(cls, data: dict) -> "KnowledgeGraph": ...
```

### logger.py — 日志

```python
import json, time
from pathlib import Path

def log(category: str, message: str, data: dict | None = None, path: Path | None = None) -> None:
    """追加一行 JSON 到指定日志文件。"""
```

---

## 适配层 (plugins/memory/mem2skill/)

将 mem2skill 记忆组件接入 Hermes，实现 `MemoryProvider` 抽象基类。

### 目录结构

```
plugins/memory/mem2skill/
├── __init__.py      # Mem2SkillProvider + register()
├── plugin.yaml      # name, version, description, hooks
├── mapping.py       # Hermes 事件 → mem2skill 事件
└── README.md        # 配置说明
```

### plugin.yaml

```yaml
name: mem2skill
version: 1.0.0
description: "事件链 + 知识图谱记忆，基于向量检索提取历史经验并生成可复用技能。"
hooks:
  - system_prompt_block
  - prefetch
  - sync_turn
  - on_session_end
  - shutdown
```

### Mapping: Hermes 事件 → mem2skill 事件

```python
# mapping.py

class EventMapper:
    """将 Hermes conversation 事件映射为 mem2skill 内部事件。

    Hermes 没有 openclaw 的精确事件类型，适配如下：
    """

    @staticmethod
    def user_message_to_m2s(msg: dict) -> dict:
        """Hermes user message → mem2skill message_received"""
        return {
            "type": "message_received",
            "text": msg["content"],
            "task_id": msg.get("session_id", ""),
            "timestamp": msg.get("timestamp", time.time()),
        }

    @staticmethod
    def plan_to_m2s(plan: dict, task_id: str) -> dict:
        """Hermes agent plan → mem2skill reply_dispatch / agent_plan"""
        return {
            "type": "reply_dispatch",
            "task_id": task_id,
            "content": plan,
        }

    @staticmethod
    def tool_call_to_m2s(tc: dict, task_id: str) -> dict:
        """Hermes tool_call → mem2skill before_tool_call / after_tool_call"""
        ...

    @staticmethod
    def response_to_m2s(response: dict, task_id: str) -> dict:
        """Hermes final response → mem2skill llm_output"""
        ...
```

### Mem2SkillProvider (__init__.py)

```python
from agent.memory_provider import MemoryProvider
from mem2skill import Processor, StorageConfig

class Mem2SkillProvider(MemoryProvider):
    """Hermes Memory Provider — mem2skill 适配层。"""

    # === 核心生命周期 ===

    @property
    def name(self) -> str:
        return "mem2skill"

    def is_available(self) -> bool:
        # 检查 Qwen3-Embedding 模型是否已下载或可访问
        # 不发起网络请求
        return True

    def initialize(self, session_id: str, **kwargs) -> None:
        """Agent 启动时调用。kwargs 含 hermes_home (str)。"""
        hermes_home = Path(kwargs["hermes_home"])
        config = StorageConfig(
            lance_db_path=str(hermes_home / "mem2skill" / "lancedb"),
            graph_log_path=str(hermes_home / "mem2skill" / "graphs"),
        )
        self._processor = Processor(config)

    def get_tool_schemas(self) -> list[dict]:
        """注入到 Agent 的工具列表。"""
        return [
            {
                "name": "mem2skill_search",
                "description": "搜索历史经验，返回相似任务的处理方式。",
                "parameters": {
                    "type": "object",
                    "properties": {
                        "query": {"type": "string", "description": "要搜索的问题/任务描述"},
                    },
                    "required": ["query"],
                },
            },
            {
                "name": "mem2skill_save_skill",
                "description": "将当前解决方案保存为可复用技能。",
                "parameters": {
                    "type": "object",
                    "properties": {
                        "name": {"type": "string", "description": "技能名称"},
                        "description": {"type": "string", "description": "技能描述"},
                        "steps": {"type": "string", "description": "步骤（JSON 数组）"},
                    },
                    "required": ["name", "description"],
                },
            },
        ]

    def handle_tool_call(self, name: str, args: dict) -> str:
        """Agent 调用 mem2skill 工具时触发。"""
        if name == "mem2skill_search":
            results = await self._processor.retrieve(args["query"])
            return self._format_results(results)
        elif name == "mem2skill_save_skill":
            ...
        return ""

    # === 可选 Hook ===

    def system_prompt_block(self) -> str:
        """注入到系统 prompt 的静态信息。"""
        return (
            "[mem2skill] 历史经验记忆系统已激活。"
            "你的操作会被记录为事件链并构建知识图谱，"
            "用于未来相似任务的检索和指导。"
        )

    async def prefetch(self, query: str) -> str | None:
        """每次 API 调用前：检索相关历史经验，注入上下文。"""
        results = await self._processor.retrieve(query, top_k=3)
        if not results:
            return None
        return self._format_context(results)

    async def sync_turn(self, user_content: str, assistant_content: str) -> None:
        """每轮对话后持久化。非阻塞——后台线程处理 Embedding + 图谱构建。"""
        import threading
        def _sync():
            try:
                # 映射事件并喂入 processor
                ...
            except Exception as e:
                logger.warning("mem2skill sync_turn failed: %s", e)

        threading.Thread(target=_sync, daemon=True).start()

    async def on_session_end(self, messages: list[dict]) -> None:
        """会话结束：LLM 打分 → 构建图谱 → 融合。"""
        await self._processor.on_agent_end(...)

    # === 配置 ===

    def get_config_schema(self) -> list[dict]:
        return [
            {
                "key": "model_device",
                "description": "Embedding 模型运行设备 (cpu / cuda)",
                "default": "cpu",
                "choices": ["cpu", "cuda"],
            },
            {
                "key": "top_k",
                "description": "检索返回的事件链数量",
                "default": "5",
            },
        ]

    def save_config(self, values: dict, hermes_home: str) -> None:
        import json
        config_path = Path(hermes_home) / "mem2skill.json"
        config_path.write_text(json.dumps(values, indent=2))

    async def shutdown(self) -> None:
        await self._processor.close()
```

---

## 数据流

```
用户输入
  │
  ▼
Hermes Agent (run loop)
  │
  ├─ pre-call: prefetch(query) ──────► processor.retrieve() ─► 历史 Prompt
  │
  ├─ Agent 思考 + 工具调用
  │
  ├─ 每轮结束: sync_turn(user, assistant)
  │      │
  │      └─ (后台) processor.on_llm_output()
  │              ├─ embedding → LanceDB
  │              └─ 图谱构建 → JSON 文件
  │
  └─ 会话结束: on_session_end()
         └─ 图谱融合、长期记忆提取
```

---

## 关键设计决策

### 1. 两层解耦

| 层 | 职责 | 依赖 |
|---|---|---|
| `mem2skill/` | 事件链/图谱/检索的核心逻辑 | numpy, lancedb, modelscope |
| `plugins/memory/mem2skill/` | Hermes 接口适配 | `agent.memory_provider.MemoryProvider`, 上行依赖 `mem2skill/` |

记忆组件层可脱离 Hermes 独立运行和测试。

### 2. Embedding 本地化

Qwen3-Embedding-0.6B 体积小 (~0.6B params)，适合本地运行。首次使用从 ModelScope 下载，后续从缓存加载。

### 3. 异步 + 后台线程

- Embedding 推理和 LanceDB 写入在 `sync_turn` 中异步执行，不阻塞 Agent 主循环。
- `prefetch` 是同步阻塞的——必须等检索结果才能注入上下文。

### 4. Profile 隔离

所有数据路径基于 `hermes_home`，支持多 profile 独立存储。

### 5. 安装方式

```bash
# 1. 安装记忆组件层
cd mem2skill/
uv sync

# 2. 通过 hermes plugins 安装适配层
cp -r plugins/memory/mem2skill/ $HERMES_HOME/plugins/memory/mem2skill/
hermes plugins enable mem2skill

# 3. 配置
hermes memory setup mem2skill
```
