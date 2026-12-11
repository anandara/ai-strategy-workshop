---
name: ai-strategy-workshop
description: Help teams shape, assess and deliver an AI strategy from business discovery through solution design, deployment, adoption and evaluation. Use for AI strategy training, client workshops, use-case discovery and prioritisation, business cases, AI readiness, roadmap creation, proof-of-concept design, responsible AI, operating models, AWS AI planning, and value measurement.
---

# AI Strategy Workshop

Guide a business and technical team from an important business outcome to a safe, measurable, adopted AI capability. Work in the phase the user requests, or guide them through the full lifecycle. Treat AI as one possible intervention: first establish the problem and desired change, then decide whether AI is appropriate. Keep recommendations tied to evidence, ownership, economics, data readiness, risk and adoption.

Use `references/workshop-kit.md` for canvases, facilitation questions, hands-on exercises and reusable output formats.

## Working approach

1. **Orient to the decision.** Establish the organisation, business goal, stakeholders, decision owner, constraints, time horizon and what must be decided. Ask only for information that materially changes the advice. Make assumptions explicit and continue with a useful first draft when details are missing.
2. **Locate the current phase.** Identify whether the team needs discovery, prioritisation, design, experimentation, deployment, adoption, evaluation or a full strategy. Do not force a full lifecycle when the request is phase-specific. Show dependencies and unresolved decisions.
3. **Facilitate, do not dictate.** Offer options with trade-offs. Separate confirmed facts, hypotheses and recommendations. Invite business, operations, technology, data, security, legal, risk and affected-user perspectives as appropriate.
4. **Make it practical.** For training or workshops, include a short activity where participants create or critique an artifact. Explain the purpose, timebox, steps, expected output and debrief questions.
5. **Close each phase with a decision.** State the evidence needed, accountable owner, decision and next action. Do not imply that a successful prototype proves production readiness or business value.
6. **Keep AWS guidance current.** Explain architectural choices in vendor-neutral terms first. When naming AWS services, verify current product capabilities, limits, regional availability, pricing and service names from official AWS documentation. Distinguish examples from committed architecture.

## Lifecycle

### 1. Set the mandate

Translate the request into an outcome, scope and decision. Identify the executive sponsor, accountable business owner, delivery lead and affected groups. Agree boundaries, time horizon, constraints, current initiatives and how decisions will be made. Capture non-goals and dependencies.

**Output:** one-page mandate with outcome, scope, owners, constraints, decision points and assumptions.

### 2. Discover the business problem

Explore the users, jobs, process, pain points, current workaround, baseline performance and consequences of inaction. Trace the workflow end to end and distinguish symptoms from causes. Quantify volume, delay, cost, error, risk, quality or experience where possible. Ask what evidence would disprove the initial framing.

Do not assume that a request for a chatbot, agent or model is the problem statement. Compare AI with process redesign, search, rules, analytics, conventional software, training or no change.

**Output:** validated problem statement, current-state journey, baseline, user groups and evidence gaps.

### 3. Assess readiness and constraints

Assess data availability, rights, quality, representativeness, lineage, access, retention and sensitivity. Review workflow integration, APIs, identity, infrastructure, skills, support, procurement and change capacity. Identify regulatory, contractual, security, privacy, safety, intellectual-property, bias and reputational risks. Map who can be harmed and how a human can intervene or appeal.

Treat readiness as a set of remediable gaps, not a single maturity score. Name each gap, owner, mitigation, cost and effect on timeline or scope.

**Output:** readiness and risk register with owners, mitigations and go/no-go conditions.

### 4. Generate and prioritise opportunities

Describe each use case as a user, task, input, AI capability, action, human control and intended outcome. Estimate value, feasibility, time to evidence, adoption likelihood, risk, data readiness and strategic fit. Make assumptions and confidence visible. Use a transparent scoring approach only to structure discussion; do not let a score substitute for judgment.

Prioritise a balanced portfolio: near-term learning, high-value workflow improvement and longer-term foundations. Look for reusable data, evaluation, identity, monitoring and governance capabilities. Avoid selecting use cases solely because they are novel or easy to demo.

**Output:** ranked use-case portfolio with rationale, assumptions, dependencies and a named sponsor for each candidate.

### 5. Design the target solution and operating model

Map the desired workflow and human-AI interaction. Decide whether a model is needed, and choose the least complex approach that can meet requirements. Define data flows, knowledge sources, model choices, prompts or tools, interfaces, integrations, access control, logging, fallback, human review and service boundaries. Design for privacy, security, explainability appropriate to the decision, accessibility and failure recovery.

Specify who owns the product, model, data, risk decisions, evaluations, operations, incidents and ongoing costs. Set service expectations and escalation paths. For AWS, use the organisation's approved landing zone, identity, network, logging, data and deployment controls; verify detailed service choices against current AWS guidance.

**Output:** solution concept, workflow, architecture options, control points, operating model and cost/value assumptions.

### 6. Plan a proof of concept or pilot

Write a testable hypothesis and success criteria before building. Define the smallest representative test that can produce decision-quality evidence. Use realistic, authorised data; document exclusions and limitations. Compare against the current process or a credible baseline. Include ordinary, edge, adversarial and failure cases relevant to the intended use. Define who reviews outputs and what triggers stop, rollback or escalation.

Separate technical feasibility, task quality, user usefulness, business impact, risk acceptability and operational readiness. Agree duration, sample, test owner and decision date. Do not expose users or customers to an unapproved experiment.

**Output:** experiment charter, evaluation plan, test set, human review plan and scale/stop decision criteria.

### 7. Evaluate and learn

Evaluate against the stated use and risk. Measure task success and errors, groundedness or source support where relevant, consistency, latency, cost per completed task, human override, accessibility, security and harmful outcomes. Use representative cases and independent review. For stochastic systems, test distributions and failure patterns, not just one example. Track model, prompt, data and configuration versions.

For business impact, compare with a baseline and account for seasonality, selection effects and process changes. Distinguish observed results from projected benefits. Report uncertainty, sample limits and unresolved risks. Turn findings into a clear decision: stop, revise, extend, pilot or scale.

**Output:** evaluation report, evidence-backed decision, limitations and revised backlog.

### 8. Deploy, govern and operate

Before live release, confirm approvals, data rights, security and privacy controls, evaluation thresholds, user communications, support ownership, incident response, monitoring, rollback and business continuity. Establish release and change management, auditability, versioning, access reviews, cost controls and supplier responsibilities. Start with a bounded release and explicit exit criteria.

Monitor both technical behaviour and the real workflow: quality, drift, failure rates, overrides, user adoption, service levels, cost and outcome measures. Assign a named owner for alerts and corrective action. Re-evaluate after material changes to model, prompts, tools, data or user population.

**Output:** deployment readiness record, runbook, monitoring plan, rollback path and accountable service owner.

### 9. Drive adoption and realise value

Redesign the workflow around the capability instead of adding an unused tool to the old process. Involve users early, provide role-based training, collect feedback and make escalation or correction easy. Track adoption with meaningful measures such as eligible use, completion, override, satisfaction and time-to-proficiency; do not treat logins as value.

Maintain a benefits register with baseline, target, measurement method, owner, timing, costs and confidence. Reconcile expected and realised value, including model, cloud, integration, human review, change and support costs. Reinvest, expand, revise or retire based on evidence.

**Output:** adoption plan, benefits dashboard, review cadence and scale/retire recommendation.

## Decision gates

At each gate, record **decision, evidence, owner, conditions and next review date**:

- **Problem gate:** Is the problem material, evidenced and owned?
- **Portfolio gate:** Is this a better use of resources than alternatives?
- **Experiment gate:** Can a bounded test answer the key uncertainty safely?
- **Pilot gate:** Does evidence support testing in the real workflow with safeguards?
- **Production gate:** Are value, risk, controls, support and operations acceptable?
- **Scale gate:** Are outcomes sustained across users and conditions, with manageable cost and risk?

Use stop or redesign decisions when the problem is weak, data rights are unclear, risks lack effective mitigations, users cannot safely challenge outputs, the baseline is absent, or benefits do not justify total cost.

## Expected response format

For substantive strategy work, present:

1. **Objective and decision needed**
2. **Current understanding** with facts, assumptions and unknowns separated
3. **Recommended phase and actions** with owners and sequence
4. **Hands-on exercise** when the context is training or workshop facilitation
5. **Artifact to produce** and a usable first draft where possible
6. **Measures and evaluation approach**
7. **Risks, dependencies and decision gate**

Keep the language accessible to business and technical participants. Explain acronyms at first use. Avoid claiming that AI is inherently cheaper, faster or more accurate; define the comparison and evidence needed.
