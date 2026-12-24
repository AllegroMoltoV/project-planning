---
name: project-planning
description: Create or revise an implementation plan for an ambiguous, high-impact or multi-session change. Use for scoping, dependencies, acceptance checks, independent review and approval before coding. Skip routine edits and requests limited to critiquing an existing proposal.
---

# Plan a change through approval

Start with the outcome the requester needs. Keep implementation on hold until the requester approves the specific scope. Treat proposed tools and intermediate steps as options until you establish why the outcome requires them.

## Recover the current decision

Find the project's authoritative plan or ask for the latest handoff if one is referenced but inaccessible. Match by objective, even after a rename. Read the recorded decisions, review status and approved scope before scheduling work. Resume from the first unresolved dependency. A new session or revision does not reset the review.

Inspect authorized sources first. Trace the current behavior to relevant paths, interfaces, tests and operational constraints. Distinguish observations from assumptions. If access is limited, identify the missing evidence and the earliest check that could change the approach. Ask only for consequential choices the available evidence cannot settle. Lead with the decision that determines the scope. Defer details that depend on it. Distinguish the proposer from the approver and record acceptance or rejection explicitly. Silence never grants approval.

At resumption and before dependent work, check unresolved decisions by ID against their due dates or observable triggers. When due, surface the evidence and obtain the owner's decision before proceeding. Keep a pointer across handoffs, even after closing a task.

## Build one portable record

Link to the authoritative decision or keep a single entry in the plan. For Confirmed, record the approver, date and evidence. For Provisional, explain the assumption and the test for keeping or withdrawing it. For Open, state the question and missing evidence. Both pending states need an owner and a date or event. On approval, link the outcome to its predecessor and refresh the current specification.

Use the existing planning location when available and writable. Otherwise return the complete record in chat for reuse. Never claim a save without confirmation. Keep one current version with enough detail for a fresh session.

- State the outcome, affected surfaces, invariants, exclusions and observable completion conditions.
- Connect each requirement to a proposed action and a check with an expected result. Order actions by dependency. Put checks that could invalidate later steps first and state what changes if they fail.
- Give realistic alternatives for material decisions, the tradeoff and a recommendation. Record confirmed decisions with their basis. For provisional choices, name the deciding party and trigger.
- Include failure cases and a recovery path for risky changes. Assign routine work to the agent. Reserve decisions, approvals and access only the requester can supply for them.
- Record review status, material findings and their disposition, approval status and scope, remaining blockers and next action. Keep private context out of shared records.

## Challenge the plan once per objective

Check the record first. If a review already ran, reuse the findings. If status is uncertain, recover it before requesting another review.

When authorized and available, use one independent read-only reviewer with comparable or stronger capabilities and no inherited conversation. Pass only the standalone record or its accessible reference, the authorized workspace location if needed, and this brief.

> Accept the goal. Challenge the necessity of each proposed step. Look for unsupported assumptions, simpler paths and failures that could defeat the outcome, feasibility, safety or acceptance checks. Cite inspected files and lines or commands and observations. Separate unverified concerns. Omit style preferences. Make no changes.

Record the actual outcome. If independent review is unavailable or fails, mark it incomplete, perform a clearly labeled self-review using the same brief and surface the residual risk to the requester. Never count self-review as independent review.

## Simplify and stop for approval

Verify material findings against the evidence. Incorporate supported corrections. Map the revised steps back to the requirements, merge duplicate checks and cut steps with no purpose. Confirm each accepted finding still has a remedy.

Return the current plan and the decision needed, with options and a recommendation where a choice remains. Stop before implementation. Record the requester's actual answer and its limits. If evidence changes a premise, revise affected steps and checks together and obtain agreement on changed decisions before proceeding. If you gave incorrect evidence, correct the record, explain the impact and seek reconfirmation only for decisions that relied on it. Preserve decisions that still hold. Never delegate a denied operation to bypass a restriction.

See [a worked planning and resumption example](references/example.md) for the level of detail.
