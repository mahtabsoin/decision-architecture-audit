---
name: decision-architecture-audit
description: Audit any agentic product, workflow, or multi-agent system to eliminate human decision bottlenecks. Runs a structured diagnostic interview (and optional codebase/workflow scan), sorts every human touchpoint across the Four Moves (Act, Show, Bound, Escalate) and 16 decision patterns, assigns policy-level accountability, flags approval-fatigue and Oversight Paradox traps, and outputs a concrete Decision Router and non-chat UI specification.
---

# Decision Architecture Audit

Use this skill when a user wants to design, audit, or improve human-in-the-loop (HITL) decisions in an AI agent, workflow, or enterprise product, especially when chat-based approvals stall parallel work or trigger approval fatigue.

## Core Mental Model

- **Chat conflates three planes:** execution logs, artifacts, and human decisions. Separate them.
- **Asymmetry:** compute is cheap and parallel; human attention is scarce, bursty, and sequential. In Iqbal and Horvitz's field study (CHI 2007), alerts pulled workers away for 8 to 9.5 minutes on average, followed by another 11 to 16.5 minutes to resume the original task.
- **Two-Layer Router Rule:** deterministic rules set the stakes and hard ceilings; model confidence only routes inside those rules. Interrupt a human only when expected error cost exceeds interruption cost, accounting for waiting cost and whether human input actually beats the default.
- **Accountability Shift:** accountability does not vanish when agents act autonomously; it moves from the individual action to the policy envelope and its author.
- **Goal:** live in the High Automation + High Human Control quadrant (Shneiderman), avoiding passive rubber-stamping (Bainbridge's Oversight Paradox).

---

## Step 1: Inventory the System (Questionnaire or Codebase Scan)

If a codebase, workflow diagram, or product spec exists in the workspace, inspect it first to extract all agent actions, tool calls, prompts, and approval gates. Then run a concise diagnostic interview (1 to 2 tightly grouped batches, never 15 turns) covering:

1. **Agents & Parallelism:** How many agents or long-running tasks run concurrently per human operator? Are they interactive or background/ambient?
2. **Action Inventory:** What are the top 5 to 10 actions agents take or propose (from low-stakes drafts and reads to irreversible writes, spend, customer comms, or physical/ops dispatch)?
3. **Current Bottlenecks:** Where do workflows stall waiting for a human today? Which approvals do humans currently rubber-stamp without reading?
4. **Organizational Matrix & Ownership:** Who is accountable for each class of risk (Security, Legal, Finance, HSE, Ops Lead)? For actions the agent takes without asking, who owns the policy that authorized them?
5. **Reversibility & Sandboxing:** Which actions can be made reversible via branches, staging sandboxes, draft states, or timed cancellation windows?
6. **Tacit Context & Failure Cost:** Where does critical decision context live (structured DBs vs. phone calls, voice notes, Slack, people's heads), and what is the cost of both a bad call and a slow wait?

---

## Step 2: Sort Every Decision Into the Four Moves and 16 Patterns

For each decision point from Step 1, evaluate:
- **Reversibility:** Easy to undo (two-way door) vs. Hard to undo (one-way door)
- **Clarity:** Clear rules (can write the rule upfront) vs. Judgment call (you know it when you see it)
- **Delay Cost & Human Edge:** How costly is waiting, and does asking the human meaningfully outperform the agent's default?

Assign each decision to one of the **Four Moves**, then pick the right pattern from the **16 ways to decide**:

### Move 1: Act (Easy to undo × Clear rules)
1. **Act, then rewind:** take the best default, log the assumption to an Assumptions Ledger, and keep running; rewind to a checkpoint if a human disagrees.
2. **Policy envelope:** sign upfront limits (spend, scope, allowed tools); escalate only when crossing a boundary.
3. **Learned precedent:** compile past overrides into visible preference memory ("Chose X based on your last 4 approvals. Override?").
4. **Shadow mode:** log what the agent would have done alongside a human; graduate to autonomous execution once agreement clears target (e.g., 95% over 50 runs).
5. **Audit sampling:** auto-run 100%, deeply QA a random 5% sample plus anomalies; trip a circuit breaker back to approvals if disagreement spikes.

### Move 2: Show (Easy to undo × Judgment call)
6. **Parallel variants:** generate 2 or 3 real options in parallel so the human picks by recognition instead of describing in the abstract.
7. **Cheap proxy:** approve a low-fidelity version first (5-line outline, wireframe, dry-run diff, or 3 rows out of 10,000) before full compute.
8. **Live steering:** skip modal approval gates; let the human adjust live constraints on a shared canvas while the agent adapts mid-flight.
9. **Partial approval:** accept safe hunks in a multi-step plan, edit a couple inline, and park only the contested piece.

### Move 3: Bound (Hard to undo × Clear rules)
10. **Pre-flight contract:** lock hard constraints upfront (budget, audience, allowed tools) so the agent runs uninterrupted to completion.
11. **Timed veto:** announce an action with a bounded countdown window before commit (only if alert delivery is reliable).
12. **Canary rollout:** execute on a small real slice first (e.g., 10 real accounts out of 180), inspect results, then approve scaling up.
13. **Critic check:** an independent policy or domain agent (Security, Legal, HSE, Brand) reviews the plan; page a human only when worker and critic disagree.

### Move 4: Escalate (Hard to undo × Judgment call)
14. **Decision inbox:** pull decisions out of chat into one structured queue; park only the blocked piece while other agents continue.
15. **Role routing:** route each call to the person with authority (Security, Finance, HSE) or require a two-person quorum for critical commits.
16. **Stop and ask:** the agent halts and waits. Chat gives you only this one; reserve it for rare, one-way, atomic calls where nothing else can safely proceed.

---

## Step 3: Run the Anti-Pattern & Risk Check

Audit the proposed design for six failure modes:
- **Chat Conflation:** Are logs, artifacts, and approvals still sharing one scrolling stream?
- **Uncalibrated Self-Routing:** Is the model deciding its own blast radius without deterministic policy ceilings?
- **Orphaned Accountability:** Does every `Act` rule have a named human policy owner?
- **Approval Fatigue & Oversight Paradox (Bainbridge):** Are high-stakes prompts passive *"Looks good? [Approve]"* confirmations instead of contrast-first cards (options, trade-offs, diffs)?
- **Stated-vs-Revealed Drift:** Is Pre-flight contract being misapplied to judgment/taste calls that belong in `Show`?
- **Silent Single-Point Stall:** Can one busy or offline human freeze an entire multi-team workflow?

---

## Step 4: Output the Decision Architecture Blueprint

Deliver a concise, actionable blueprint containing:

1. **Executive Summary:** Current bottleneck diagnosis and expected shift in human interruptions vs. active steering.
2. **Decision Routing Table:** Every decision mapped to:
   - `Decision` | `Move (Act/Show/Bound/Escalate)` | `Pattern(s)` | `Policy / Decision Owner` | `Circuit Breaker`
3. **Non-Chat UI Specification:** Exact layout for the three separated planes:
   - **Execution Canvas** (live state, artifacts, tacit context)
   - **Assumptions Ledger** (optimistic actions logged here + rewind granularity)
   - **Decision Inbox** (exact fields on a contrast-first Decision Card)
4. **Decision Quality Metrics:** How the team will verify decisions got *better*, not just faster (reversal rate, escaped mistakes by move, judgment vs. hunting ratio).
5. **Autonomy Graduation Roadmap:** Day 1 (Shadow mode + Policy envelope) -> Month 3 (Earned autonomy + Learned precedent + Audit sampling).
