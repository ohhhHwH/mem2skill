# mem2skill

将对话任务抽象为事件链与知识图谱，基于向量检索提取历史经验，自动生成/迭代可复用"技能"。

## 流程

用户输入 → Query 向量检索 → 返回 Agent 指导 Prompt → Agent 规划 → Tool call + Tool output → Agent 生成最终结果 → 结果返回 → 保存事件链到图谱 → 图谱匹配 → 相关经验检索 → 下次指导 Prompt

## 接口函数

### Query 检索/保存

事件 `message_received` 触发，检索历史记忆。

流程：
1. 提取用户输入文本
2. 生成文本向量 (embedding)
3. 在 LanceDB 中进行 ANN 近似搜索，返回 top-k 相似事件链
4. 同时创建当前任务的 EventChain，开始收集后续事件

若有对上一次回答的评价，调用 LLM 生成打分（准确度/速度/格式）并更新事件链，相似事件链做知识图谱对齐，提取共性生成长期记忆。

返回值：包含历史经验的 Prompt 字符串。

### 图谱建立/存储

**`reply_dispatch` / `agent_plan`**：根据 taskId 新建 EventChain。

**`agent_end`**：
1. 根据 toolCallId 关联 tool_call 与 tool_result，视为一个节点
2. 若 tool_call 查询字符串在之前 tool_result 中能匹配到，建立依赖关系/图谱边
3. LLM 分析 thinking 内容打分，设置 outcome (success/failure/partial)

**`llm_output`**：
1. LLM 打分设置 outcome
2. 生成问题向量摘要
3. 保存事件链摘要到 LanceDB
4. 构建知识图谱节点 (Intent → Action → Outcome) 和关系 (TRIGGERS, LEADS_TO, RESULTS_IN)
5. 保存图谱到本地文件
6. 图匹配：知识融合提取
7. 清理内存中活跃事件链

输出：`<指定目录>/temporaryEventchain/<事件摘要>.md`

## API

### types.py — 核心类型

- **MEvent** — 事件节点 (user_query / tool_call / ai_response / error)，含 metadata (toolName, parameters, result, success, duration, timestamp)
- **EventChain** — 完整 Query→Plan→ToolCalls→Response 过程，含 userIntent, events, toolSequence, outcome, embedding
- **GraphNode** / **GraphRelationship** — 知识图谱节点 (Intent/Action/Context/Outcome) 与关系 (TRIGGERS/REQUIRES/LEADS_TO/RESULTS_IN)
- **RetrievalResult** — 向量检索结果 (chain + score)
- **StorageConfig** — 存储层配置 (lanceDbPath + graphLogPath)

### storage.py — 存储层

LanceDB 向量检索 + 本地知识图谱文件。

```python
class Storage:
    def __init__(self, config: StorageConfig): ...
    async def init(self): ...
    async def close(self): ...

    # LanceDB 向量存储 (表 "event_chains"，首次写入自动建表)
    # 存储: id, taskId, userIntent, toolSequence(JSON), outcome, timestamp, chainJson, vector
    async def save_event_chain(self, chain: EventChain): ...

    # ANN 近似检索, score = 1 / (1 + distance)
    async def search_similar(self, embedding: list[float], top_k: int = 5) -> list[RetrievalResult]: ...

    # 图谱持久化
    async def save_graph(self, chain_id: str, nodes: list[GraphNode], rels: list[GraphRelationship]): ...
    async def query_by_intent(self, intent_label: str) -> list[GraphNode]: ...
```

### processor.py — 事件链构建 + Query 检索

核心处理器，管理 `active_chains: dict[taskId, EventChain]`。

```python
class Processor:
    def __init__(self, config: StorageConfig): ...
    async def init(self): ...
    async def close(self): ...

    async def on_message_received(self, event) -> list[RetrievalResult]: ...   # 向量检索 + 创建 EventChain
    def on_reply_dispatch(self, event): ...                                      # 获取或创建 EventChain
    def on_before_tool_call(self, event): ...                                    # 追加 tool_call 事件
    def on_after_tool_call(self, event): ...                                     # 回填同 toolCall 的 result
    async def on_agent_end(self, event): ...                                     # 打分 → 保存 → 建图 → 清理
```

### logger.py — JSON Lines 日志

```python
def log(category: str, message: str, data: dict | None = None): ...
```

## 测试

```bash
pytest
pytest test/test_simulate.py
pytest test/test_retrieval.py -v
```
