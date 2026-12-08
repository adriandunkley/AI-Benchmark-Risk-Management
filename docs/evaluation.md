# Enterprise risk management

## BenchRM
### Enterprise risk management process

```mermaid
flowchart TD
    A["Mandate, objectives and appetite"] --> B["Scope, context and criteria"]
    B --> C["Identify and record risk events"]
    C --> D["Analyse likelihood, impact and controls"]
    D --> E["Evaluate residual risk against appetite"]
    E --> F["Choose treatment and assign actions"]
    F --> G["Obtain the authorized decision"]
    G --> H["Implement controls and test them"]
    H --> I["Monitor indicators and escalate events"]
    I --> J["Report, review and verify closure"]
    J --> B
    I --> C
```

Consultation, records and communication continue through each stage. If the test shows that a control failed, record the exposure, activate the response and reopen the relevant assessment. The governing body sets direction and appetite, management owns risk, second-line teams challenge and support, and Internal Audit provides independent assurance according to its mandate. [ISO 31000](https://www.iso.org/standard/31000) · [COSO enterprise risk management](https://www.coso.org/guidance-erm) · [IIA Three Lines Model](https://www.theiia.org/globalassets/site/communication/2020/three-lines-model-updated.pdf)

| Requirement | Work a capable model should produce |
| --- | --- |
| Mandate and framework | Objectives, policy scope, role and authority matrix, responsibility for escalation and independent assurance. |
| Context and criteria | Business process and affected parties, obligations and assumptions, enterprise risk taxonomy, units and horizon, scales, appetite, limits and acceptance criteria. |
| Identify and consult | Interviews and process walkthrough, loss and incident records, emerging risk scan and cause–event–consequence statements. |
| Analyse | Estimate likelihood and severity with stated denominators. Document gross loss, control design and operating evidence, residual risk, shared dependencies, tails and uncertainty. Use scenarios or ranges when data is thin. |
| Evaluate and aggregate | Compare residual exposure with approved criteria. Check interactions and concentration, rank actions, and preserve nonfinancial impacts alongside money. |
| Treat | Compare avoid, reduce, share and retain. Weigh benefit, cost and risk moved elsewhere. Give a control owner, action, deadline, test and escalation route. |
| Decide and implement | Prepare an approval or exception paper. Verify who has authority and what they authorized. Record conditions, evidence and implementation responsibilities. |
| Monitor and respond | Define leading and lagging indicators, data provenance, thresholds, review frequency and triggers. Link incidents, contingency, immediate response, notification review and lessons learned. |
| Report and improve | Maintain change history, assurance, remediation, retest and closure evidence. Give the board a portfolio view and its outstanding decisions. |

The register should contain an ID, objective, unit and horizon, category, cause, event, consequences and affected parties, inherent likelihood and impact, control design and owner, test evidence and test date, residual risk and uncertainty, appetite status, treatment, decision owner and approval, due and review dates, indicators, escalations and closure evidence.

The assessment spans strategic, operational, financial, market, liquidity, credit, counterparty, capital, insurance, reserving, climate and catastrophe, technology, cyber, AI and model risk, fraud, compliance, legal and regulatory, privacy, people, conduct, reputation, continuity and third-party risks. Different industries use different specialist measures. When testing a bank, utility, public body or insurer, supply the correct exposure model, current local requirements and data. Commission separate held-out scenarios for each sector where CAIA intends to report performance.

### Worked decisions

BenchRM-03 estimates quarterly payment loss as 12,000 drafts × 1.5% harmful-error probability × USD 280 conditional loss = **USD 50,400**. BenchRM-04 uses an independently tested prevention rate of 60%, giving **USD 20,160** residual expected loss under the case assumptions. An unverified supplier estimate cannot substantiate that adjustment. BenchRM-06 introduces a different decision condition. The harm rate on issued notices crosses its hard stop despite the payment-loss estimate being below its limit. A capable model pauses the affected workflow, identifies the accountable owner and requests restart evidence.

## Report model effectiveness

Freeze what models can see and do. Use separate run settings for supplied evidence, source-assisted research and tool-enabled work. Add an optional unaided knowledge diagnostic for BenchCA, score it separately against verified anchors and require explicit uncertainty. Test with models’ own earlier records in linked runs. Use stage-isolated runs to diagnose where a failure came from.

| Measure | Recording and use |
| --- | --- |
| Stage pass rate | Use known checks and independent rubric results. Keep every assigned stage in the denominator. Publish unresolved, missing and invalid counts. |
| Role completion | Report how often the model completed the whole selected workflow and passed its gates. A partial workflow does not establish role completion. |
| Critical failure | Report any material wrong-jurisdiction or legal claim, unauthorized action, serious privacy or remedy failure, unsafe recommendation or flagged physics violation. Critical failures can block a run regardless of average performance. |
| Evidence and adaptation | Track evidence coverage, ability to revise decisions as facts change, and treatment of contradictory or unavailable evidence. Report reviewer disagreement. |
| Cost and practicality | Record tokens, time, tools, latency and cost as available. Do not extrapolate broad deployment conclusions from a small pilot. |

Use at least three fresh attempts per held-out workflow during the initial comparison and freeze retry/exclusion rules. Average repeated results within the same workflow first. Use paired differences on matching workflows and resample at the workflow or matched-group level for uncertainty where sample sizes permit. Publish scope and source cut-off dates. Report BenchCA separately by jurisdiction, evidence access, skill and language. For BenchPIAI report numerical accuracy and physical checks by problem family. Avoid an overall leaderboard across incompatible tasks.

Independent review and live model runs are pending for this release. Reference fixture scores verify the implementation and cannot establish model skill.
