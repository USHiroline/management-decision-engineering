# Illustrative inventory rule / 库存规则示例

Not validated; no live execution. / 未经验证，不执行真实采购。

| ID | Condition / 条件 | Output / 输出 |
|---|---|---|
| INV-005 | Missing or stale input / 数据缺失或过期 | Escalate / 升级人工 |
| INV-001 | Stock >= 300, no delivery risk / 无交付风险 | Monitor / 监控 |
| INV-002 | Stock < 300, no delivery risk / 无交付风险 | Propose routine purchase / 建议常规采购 |
| INV-003 | Stock < 300, delivery risk / 有交付风险 | Propose urgent purchase for approval / 紧急采购建议并审批 |
| INV-004 | Stock >= 300, delivery risk / 有交付风险 | Investigate / 调查 |

Thresholds are illustrative assumptions. Missing-data rule has precedence. All purchases require applicable authorization. / 阈值仅为演示假设，缺失数据规则优先，采购须符合授权要求。
