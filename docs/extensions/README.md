# 扩展登记

这里登记不属于 core 的可选能力。**extension 可以没有，core 不能少。**

边界定义见 [核心与扩展](../核心与扩展.md)。

## 当前登记

| id | 能力 | 状态 | 宿主 | 说明 |
|---|---|---|---|---|
| `deep-scan` | 文件级深扫、起点策略、在途去重、命中时间线 | experimental | DSH / MVP | 索引查不到或找附件时用；必须返回 `complete/coverage` |
| `streaming` | 增量返回、面板轮询、后台继续扫 | experimental | DSH / MVP | 只影响体验；不能把部分结果标成完整 |
| `citations` | 回答来源、块 id、面板 `?block=` 深链 | experimental | DSH / MVP | 不改变检索语义；没用到就不要贴来源 |
| `panel` | 本地面板、小窗、拖动/收起/缩放 | experimental | DSH / MVP | 可选 UI；MCP 客户端可以完全不用 |
| `backup` | 整库打包、覆盖/合并恢复 | stable | MVP | 不改变数据模型 |

## extension 的最低要求

1. **声明**：id、状态、依赖、支持宿主；
2. **不越权**：不直接写主库，不绕过人审和反例规则；
3. **不撒谎**：部分结果必须带 `complete=false` 或覆盖率；
4. **可移除**：去掉这个 extension，core 仍能独立实现和通过一致性清单；
5. **不污染 core**：宿主专属字段、工具名、提示词放在 host/extension，不写进数据模型。

## 什么时候升 spec

- core 的语义、字段、权限、反例生命周期变化 → 升 `spec-vX.Y`；
- extension 内部策略变化 → 只升实现版本，不动 spec；
- 新增可选 extension → 先在登记表标 `experimental`，稳定后再标 `stable`。
