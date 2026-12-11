# AI Strategy Workshop Kit

Use these lightweight canvases to help a group make decisions. Adapt them to the organisation and the time available. Capture unknowns rather than filling gaps with invented facts.

## Discovery interview prompts

### Business outcome and problem

- What outcome are you accountable for, and how is it measured today?
- Who experiences the problem? In what situation and how often?
- Walk me through the last time this happened. What steps, hand-offs and workarounds were involved?
- What does the current process cost in time, money, quality, risk or customer experience?
- What happens if nothing changes? Why is this a priority now?
- What evidence would show that our current problem framing is wrong?
- What would users do differently if the problem were solved?

### Workflow, data and controls

- Which decisions are made, by whom, using what information?
- What data exists, who owns it, what are its rights and limitations, and how representative is it?
- Which cases are sensitive, high impact, ambiguous or unsuitable for automation?
- What systems, policies, integrations and human approvals constrain a change?
- How can a user detect, correct, challenge or appeal a poor result?

### Value and adoption

- What baseline can be measured before intervention?
- Who receives the benefit, who pays the costs, and who carries additional work or risk?
- What would make affected users trust and use the changed workflow?
- What training, process change, support and communications would be required?

## Problem framing canvas

Complete this statement collaboratively:

> **[User or role]** needs to **[job or decision]** when **[context]**. Today **[evidence-backed friction]** causes **[measurable consequence]**. We will know improvement has occurred when **[outcome and measure]** changes from **[baseline]** to **[target]** by **[date]**, without worsening **[guardrail measures]**.

Then record:

| Field | Capture |
|---|---|
| Business owner | Named person accountable for outcome |
| Affected users | Roles, volumes and accessibility needs |
| Current process | Steps, systems, hand-offs and workarounds |
| Baseline evidence | Source, period, sample and confidence |
| Alternatives | Process change, rules, search, analytics, software, AI, no change |
| Assumptions | What is believed but not yet evidenced |
| Open questions | Evidence needed, owner and date |

## Use-case card

Use one card per opportunity:

- **Name and sponsor:**
- **User and job:**
- **Current workflow and baseline:**
- **Proposed intervention:** AI capability, non-AI components and human role
- **Outcome hypothesis:**
- **Measures:** baseline, target, guardrails, measurement owner
- **Data:** source, rights, sensitivity, quality, gaps
- **Feasibility:** integration, skills, operations, time to evidence
- **Risks and controls:** affected parties, failure modes, mitigations, residual risk
- **Adoption:** workflow changes, training, support, accessibility
- **Economics:** build, run, review, change and opportunity costs; benefit assumptions
- **Dependencies and decision owner:**
- **Next decision and date:**

## Prioritisation workshop

Timebox: 60-90 minutes for a small portfolio.

1. Ask participants to silently list candidate problems, not technologies.
2. Group similar problems and clarify the users and outcome for each.
3. Remove duplicates and candidates without an accountable business owner.
4. Compare each remaining case across: outcome value, strategic fit, feasibility, data readiness, time to evidence, adoption readiness and risk.
5. Mark each assessment as high/medium/low confidence and cite the evidence.
6. Discuss trade-offs as a group; do not mechanically total scores when risk or uncertainty is material.
7. Select a balanced next set: one quick learning experiment, one workflow-level value opportunity and any foundational capability needed by multiple cases.
8. Assign a sponsor, evidence-gathering action, owner and decision date to each shortlisted case.

Debrief: What evidence could change the ranking? Which stakeholder or user has not been heard? What capability can be reused? What should be stopped?

## Hands-on training exercises

### Exercise A: Problem before technology (20-30 minutes)

Give each group a technology-led request, for example “we need an AI assistant for support agents.” Ask them to identify users, jobs, current workflow, evidence, baseline and alternative interventions. Have them rewrite it as an outcome-oriented problem statement. Debrief on assumptions and missing evidence.

### Exercise B: Use-case trade-off (25-35 minutes)

Give teams three fictional candidate use cases with different value, feasibility, risk and data conditions. Have each team select one, identify the evidence that drove the choice, name the case they would defer and explain what would change their decision. Do not reward the most ambitious case by default.

### Exercise C: Evaluation design (30-45 minutes)

Ask teams to specify a hypothesis, baseline, representative test cases, quality measures, human review, guardrails, sample limits and stop criteria for a proposed AI workflow. Include difficult and failure cases. Debrief the difference between a convincing demo and evidence for a real user decision.

### Exercise D: Production readiness tabletop (30 minutes)

Walk through a hypothetical poor output, data exposure, outage or cost spike. Have participants identify detection, user protection, escalation, rollback, communications and accountable owners. Capture missing controls as actions, not generic risks.

## Experiment charter

| Section | Questions to answer |
|---|---|
| Hypothesis | What change do we expect, for which users and why? |
| Uncertainty | What is the most important unknown this test should resolve? |
| Scope | Which users, workflow, data and scenarios are included or excluded? |
| Comparator | What baseline or alternative will we compare against? |
| Measures | Task quality, errors, time, cost, adoption, risk and guardrails? |
| Evidence | Sample, source, reviewer, method and known limitations? |
| Safeguards | Consent/notice, access, human review, fallback, stop conditions? |
| Operations | Who runs the test, supports users, handles incidents and owns data? |
| Decision | What outcomes mean stop, revise, extend, pilot or scale? Who decides by when? |

## Evaluation matrix

Choose measures based on intended use and potential harm. A metric without a decision threshold or owner is not actionable.

| Dimension | Example evidence |
|---|---|
| Task performance | Correct completion, completeness, error type and severity |
| Reliability | Repeatability, latency, availability, fallback success |
| Grounding | Support from approved sources, citation validity, unsupported claims |
| User impact | Task time, correction effort, satisfaction, accessibility, override rate |
| Business impact | Outcome change against baseline, quality, throughput, cost avoided or added |
| Safety and fairness | Failure distribution across relevant groups and contexts, harm severity |
| Security and privacy | Access-control tests, data exposure, retention and audit evidence |
| Operability | Monitoring coverage, incident response, rollback time, support burden |
| Economics | Cost per successful task, including model, infrastructure, integration and human review |

Report the test population, period, sample size, test method, threshold, result, uncertainty, exclusions, known failure modes and decision. Separate measured results from forecasts.

## AI strategy roadmap template

Organise a roadmap into horizons, but attach evidence and decision gates rather than promising dates without capacity validation.

| Horizon | Focus | Typical outputs | Gate |
|---|---|---|---|
| Now | Confirm problem, owner, baseline, risk and readiness | Mandate, shortlist, evidence plan | Is there a material owned problem worth testing? |
| Next | Run bounded experiments and build shared foundations | Experiment results, reusable controls, architecture direction | Is there evidence for a real workflow pilot? |
| Later | Integrate, operate, adopt and extend proven capabilities | Production service, operating model, benefits tracking | Are outcomes sustained and controls effective? |

For each roadmap item record accountable owner, dependencies, capacity, cost range, confidence, benefits hypothesis, risks, evidence milestone and review date. Replan when evidence changes.

## Stakeholder and responsibility map

Name people or roles rather than relying on generic “the team” ownership.

| Responsibility | Accountable role to name |
|---|---|
| Business outcome and funding | Business/product sponsor |
| User workflow and adoption | Operational owner and user representatives |
| Data rights, quality and access | Data owner/steward |
| Architecture and integration | Technical/service owner |
| Security and privacy | Relevant control owners |
| Risk acceptance and escalation | Authorised decision-maker |
| Evaluation and release evidence | Independent reviewer or assurance owner |
| Service operation and incidents | Named service and support owners |
| Benefits measurement | Business benefits owner |

## Short final readout

Use this structure for a steering group:

1. **Decision requested:** what approval or choice is needed now?
2. **Problem and evidence:** who is affected and what is the baseline?
3. **Options considered:** including non-AI alternatives and reasons for selection.
4. **Expected value:** measures, assumptions, costs and confidence.
5. **Design and controls:** workflow, human role, data, architecture and key risks.
6. **Evidence to date:** results, limitations and unresolved questions.
7. **Recommendation:** stop, revise, extend, pilot, deploy or scale.
8. **Actions:** owner, date, dependency and next decision gate.
