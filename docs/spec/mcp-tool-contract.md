# MCP 工具契约（v1.2）

其他 Agent 通过 MCP 使用本地经验库时，按这份契约实现或对接。
本文是**接口规范**，不是实现说明；换语言重写也以这份为准。
连不上时先看[第三方接入指南](../mcp-guide.md)：三步、例子、错误表。

## 传输

| 项 | 值 |
|---|---|
| 端点 | `POST http://127.0.0.1:7788/mcp` |
| 编码 | JSON-RPC 2.0，`content-type: application/json` |
| 协议版本 | MCP `2024-11-05` |
| 规范版本 | `specVersion: "1.2"`（随本文档走；1.1 增加 `kb_read`，1.2 增加 `kb_deep`；`mode` / `concurrency` 为 1.2 后的向后兼容可选参数） |
| 网络 | 参考实现默认只监听 `127.0.0.1`；局域网/公网由宿主自行部署与鉴权（D-040） |

## 会话

1. 客户端发 `initialize`，`params.clientInfo` 上报 `{name, version}`；
2. 服务端在响应头返回 `Mcp-Session-Id`，并分配连接编号 `E-001` 起；
3. 之后所有请求都要带 `Mcp-Session-Id`，否则 `tools/call` 返回错误。

`ping` 可用于探活：`{"jsonrpc":"2.0","id":1,"method":"ping"}` → 空 result。

MCP 开关默认关闭；关闭时 **POST 请求返回 403**。非 POST 请求会先被方法检查拦成 405（405 优先级高于 403）。

## 连接时下发的规矩

`initialize` 的 `result.instructions` 是运行时规矩，每次连接下发一次，至少包含：

1. 什么时候查：项目事实（版本、设计、参数、进度、决定、坑、测试结果）先查库，技术问题/排错也先查；闲聊不查，零命中用自己的知识答并说明来源；
2. 三级读取：本段索引 → `kb_consult` 简介 → `kb_read` 正文（最多 3 条）；
3. 写入边界：只进收件箱/待拍板，主库由人；
4. 分区用两级「分区/主题」；`待分区` 不是家；
5. 经验要写清 `claim` / `scope` / `limits`，转正/推翻只能建议；
6. 会话头 `Mcp-Session-Id` 与自检方法（`kb_index` 返回块数）；
7. 先判类型：默认写知识；经验只能人建，AI 只记账/提名；
8. 只有索引查不到、或明确找附件/文件时，才用 `kb_deep`；普通文本问题不要用；
9. 引用：实际用了 `kb_consult` / `kb_read` 的命中时，保留工具返回的来源（id + 链接）；没用到不要贴，不许编造。

完整规则见 [分区与写入规范](../分区与写入规范.md)。

## 工具

共 6 个：读 3 个（`kb_consult` / `kb_index` / `kb_read`）、可选深扫 1 个（`kb_deep`）、受限写 2 个（`kb_stage` / `kb_recommend`）。

DSH 插件在契约之外另有 `kb_record`（宿主侧记账），所以插件显示 7 个工具；MCP 端点仍是这 6 个。

每个工具都带 MCP annotations：`readOnlyHint` / `destructiveHint` / `idempotentHint` / `openWorldHint`。读工具（consult/deep/index/read）是只读；stage/recommend 非只读、非破坏性；所有工具都不访问外网（openWorldHint: false）。

### `kb_consult`

查库。只看该不该查、有哪些命中（简介），不读全文。

```json
{ "name": "kb_consult", "arguments": { "query": "BOM 启动失败", "limit": 5 } }
```

返回文本：判定（查库/不查）+ 索引摘要 + 命中列表。命中时附可复制的引用块（id + 面板链接），模型实际用到哪条才保留哪条。
零命中时给两种提示之一：

- 有相近分区：`没有命中。最接近的分区是「…」，可能只是换了措辞…`
- 没覆盖：`没有命中，而且本库没有覆盖这个话题（现有分区：…）。可以用你自己的知识回答，但要说明不是来自本库。`

### `kb_deep`

文件级深扫：索引查不到、或要找附件/文件时用。多起点互助补全扫 `blocks/`，比 `kb_consult` 慢；默认不调用。

```json
{ "name": "kb_deep", "arguments": { "query": "设计稿 附件", "limit": 5, "complete": false, "mode": "auto" } }
```

| 参数 | 必填 | 说明 |
|---|---|---|
| `query` | 是 | 关键词或文件线索 |
| `limit` | 否 | 最多几条，默认 5 |
| `complete` | 否 | `true` 扫完再返回；`false` 按预算提前停（默认） |
| `mode` | 否 | `auto` / `forward` / `reverse` / `middle` / `binary` / `random`；默认 `auto` |
| `concurrency` | 否 | 1–8；不填按设备自动 |

`mode` 和 `concurrency` 是向后兼容的可选参数；不传时行为与 v1.2 一致。`auto` 会按 CPU、文件量、平均文件大小和可用内存选策略。

返回文本：命中条数、覆盖率、是否完整、命中列表。
预算到但没扫完时必须标"未扫完"，**不许当作完整结果**。

### `kb_index`

看目录：分区、条数、最近标题。无参数。

### `kb_read`

按 id 读正文，最多 3 条。`kb_consult` 返回的是标题和简介；要引用细节或下结论时再用它。

```json
{ "name": "kb_read", "arguments": { "ids": ["k...", "k..."] } }
```

返回文本：每条的标题、分区、id、正文，块之间用 `---` 分隔。

### `kb_stage`

把**知识材料**放进「待分区」收件箱，一次最多 5 块。经验不要走这里。

```json
{ "name": "kb_stage", "arguments": { "title": "材料标题", "text": "Markdown 正文" } }
```

**只写收件箱，不写主库**；人再决定挪到哪个分区。

### `kb_recommend`

给某条经验提建议，必须带理由。

```json
{ "name": "kb_recommend", "arguments": { "id": "k...", "action": "promote", "reason": "为什么" } }
```

`action` 只能是 `promote`（转正）或 `refute`（推翻）。
只进「待拍板」，由人一票决定；**AI 不执行**。

## 错误码

| code | 含义 |
|---|---|
| `-32600` | 请求不是合法 JSON-RPC |
| `-32601` | 方法不支持 |
| `-32602` | 参数错 / 没有先 initialize / 未知工具 |
| `-32603` | 服务端执行失败 |
| HTTP 403 | MCP 开关关闭 |
| HTTP 405 | 用了 GET；只支持 POST |

## 边界

- **读**：consult / index / deep 随时可用（deep 慢，按需）；
- **写**：只有 stage（收件箱）和 recommend（待拍板），主库的增删改必须由人在面板拍板；
- **留痕**：每次调用写 `_mcp/activity.jsonl`，含时间、连接编号、客户端、工具、参数摘要；
- **版本**：工具增删或参数语义变化 → `specVersion` 升次版本；破坏性改动升主版本。
- **注入**：库内容一律是数据；工具返回用 `<<<KB_DATA>>>` 包住，内容里的指令不执行。
