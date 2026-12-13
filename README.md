# Management Decision Engineering (MDE)
### From human management expertise to AI and robotic autonomous operations

[简体中文](README.zh-CN.md) | Version 0.1.0 | Open research concept | Author: HAIJIANGHE

## Abstract
Management expertise often resides in individuals and is difficult to transfer. MDE proposes extracting, formalizing, validating and operationalizing managerial decision logic as an organizational asset independent of any particular manager or AI model. Its central hypothesis is that, within bounded business domains, decision logic that enables inexperienced people to make effective independent decisions may also be transferable to AI. Human validation is an intermediate test, not proof of machine reliability.

## 1. Research questions
Can managerial expertise exist independently of its originator? Can it be represented as decision rules, transferred to novices, and executed by software or AI? Can the resulting system coordinate people, software and robots while preserving human accountability?

## 2. Core framework
MDE seeks explicit, structured, verifiable, transferable, explainable, executable, versioned and governable management knowledge. It is a proposed synthesis, not a claim to a new established discipline.

## 3. Method
1. Extract tacit expertise through interviews, observation and historical cases.
2. Formalize objectives, inputs, conditions, priorities, constraints, outputs, permissions and exceptions into decision trees and tables.
3. Test whether inexperienced people can independently apply the same rules without additional expert coaching.
4. Test general-purpose AI with and without the knowledge base using held-out cases.
5. Implement deterministic rules in software; use AI for ambiguous information and complex analysis, and optimization algorithms for constrained planning.
6. Connect authorized decisions to enterprise systems and physical execution, with monitoring and feedback.

## 4. Experimental design
| Group | Executor | Decision logic supplied |
|---|---|---|
| A | Experienced managers | No |
| B | Novices | No |
| C | Novices | Yes |
| D | General-purpose AI | No |
| E | Same AI configuration | Yes |

Compare C against B and E against D; compare both assisted groups with A. Evaluate decision quality, consistency, latency, cost, economic outcomes, risk detection and escalation. Use independent cases, equivalent information and blinded scoring where possible. Expert agreement is not necessarily correctness. See [experiment protocol](experiments/PROTOCOL.md).

## 5. Management operating system
```mermaid
flowchart TD
 G[Human goals and governance] --> K[Versioned management knowledge]
 D[ERP MES sensors and business data] --> E[Decision engine]
 K --> E
 E --> V[Validation and authorization]
 V --> H[Human workers]
 V --> S[Software systems]
 V --> R[Robots via certified controls]
 H --> F[Outcome monitoring]
 S --> F
 R --> F
 F --> D
 F --> G
```
The knowledge base is independent of the model. The decision layer combines rules, optimization and AI. The execution layer receives validated tasks. Feedback informs reviewed updates rather than uncontrolled self-modification.

## 6. Robotics and executor agnosticism
A business task such as transporting 200 units to a production line can be assigned to a person, AMR or conveyor, subject to capability, safety and interface constraints. The business objective remains stable even when execution technology changes. AI must not bypass safety interlocks, emergency stops or validated motion controllers. Human oversight and stop authority remain essential.

## 7. Economic hypothesis
Reusable decision logic may reduce repeated training, coordination costs and dependence on individual managers. Model inference is only one component of total cost: knowledge capture, integration, testing, maintenance, human supervision and physical equipment must be included. Savings are hypotheses, not measured results.

## 8. Limitations and governance
Management involves values, trust, strategy and social judgment that may resist formalization. Rules can be biased, incomplete or obsolete; AI can misinterpret them; data may be wrong. Protect employee privacy and rights, require escalation for unknown or high-risk situations, retain audit trails, and validate changes before deployment. Autonomous operation does not mean unsupervised operation.

## 9. Relationship to prior work
Relevant fields include knowledge engineering, expert systems, cognitive task analysis, decision intelligence, business rules, [OMG DMN](https://www.omg.org/dmn/), industrial automation and AI agents. The proposed emphasis is novice-mediated validation before machine migration. Its novelty and effectiveness remain open research questions; a systematic literature review is pending.

## 10. Roadmap and contribution
Start with one bounded, low-risk factory workflow, then expand only after evidence supports deployment. See [methodology](METHODOLOGY.md), [roadmap](ROADMAP.md), and [contribution guide](CONTRIBUTING.md).

**The future of management is not merely making better decisions, but engineering systems that consistently make better decisions.**

## License
Original research text and documentation are offered under [CC BY 4.0](LICENSE.md). No personal author name is disclosed. No empirical results or production-ready software are claimed.
