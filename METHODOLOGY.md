# Methodology / 方法论

## Knowledge capture / 知识提取
Interview the expert about actual cases, cues, alternatives, trade-offs, exceptions and counterexamples. Record the source and distinguish confirmed rules from suggestions.
通过真实案例访谈提取判断线索、备选方案、取舍、例外和反例。区分已确认规则与待确认建议。

## Rule specification / 规则定义
Each rule must have an ID, version, owner role, objective, input schema, data freshness requirement, condition, priority, output, permission, fallback and evaluation metric. Resolve conflicts explicitly. Missing or stale data must trigger a defined fallback.
每条规则定义编号、版本、责任角色、目标、输入、数据时效、条件、优先级、输出、权限、回退及评价指标。明确冲突解决机制，缺失或过期数据触发回退。

## Validation gates / 验证关卡
- Expert review / 专家审核
- Independent novice test / 无经验人员独立测试
- AI baseline and assisted test / AI 对照测试
- Shadow operation without writes / 不执行写入的影子运行
- Limited authorization and rollback / 有限授权与回滚

No gate is automatically passed by success at the previous gate. Set acceptance thresholds before testing; reject deployment when safety requirements fail.
上一阶段通过不代表下一阶段自动通过。测试前确定验收阈值，安全要求不满足时禁止部署。
