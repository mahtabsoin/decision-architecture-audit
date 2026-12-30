---
name: decision-architecture-audit
description: Audit any agentic product, workflow, or multi-agent system to eliminate human decision bottlenecks. Runs a structured diagnostic interview (and optional codebase/workflow scan), classifies every human touchpoint across the Four Moves (Act, Show, Bound, Escalate) and 16 decision patterns, assigns policy-level accountability, flags approval-fatigue and Oversight Paradox traps, and outputs a concrete Decision Router and non-chat UI specification.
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

## Step 2: Sort Every Decision Into the Four Moves

For each decision point from Step 1, evaluate:
- **Reversibility:** Reversible (easy to undo / Type 2 door) vs. Irreversible (high blast radius / Type 1 door)
- **Clarity:** Clear rules (specifiable upfront) vs. Judgment call (trade-offs, emergent ambiguity)
- **Delay Cost & Human Edge:** How costly is waiting, and does asking the human meaningfully outperform the agent's default?

Assign each decision to one of the **Four Moves**, then pick the right pattern from the **16 decision patterns**:

### Move 1: Act (Reversible × Clear Rules)
1. **Optimistic execution + checkpointed rewind:** act on default, log in an Assumptions Ledger, allow 1-click rewind.
2. **Policy envelopes & risk budgets:** approve upfront rules and spend/scope limits; escalate only on boundary crossings.
3. **Learned precedent:** compile overrides into visible preference memory (`[Override]` inline).
4. **Shadow mode & earned autonomy:** run silently alongside humans; graduate to auto-approve once agreement hits target (e.g., 95% over 50 runs).
5. **Statistical audit sampling + circuit breakers:** auto-run 100%, deeply QA a random 5% + anomalies; trip a circuit breaker back to gating if override rates spike.

### Move 2: Show (Reversible × Judgment Call)
6. **Speculative branching:** generate 2 to 3 concrete variants in parallel; convert specification into recognition.
7. **Progressive commitment (cheap proxies):** approve a low-fidelity outline, wireframe, dry-run diff, or 3-row sample before full compute.
8. **Continuous live steering:** shared canvas, pins, or constraint sliders with zero modal gates.
9. **Granular partial approval:** hunk-level accept/edit so safe items execute immediately while only contested items pause.

### Move 3: Bound (Irreversible × Clear Rules)
10. **Upfront pre-flight contract:** lock hard constraints upfront (warn against stated-vs-revealed preference drift for taste choices).
11. **Timed veto (silence-as-consent):** announce action with a countdown window before commit (only if operator alert delivery is reliable).
12. **Canary / staged rollout:** execute on a 1% slice, inspect real-world telemetry, then approve scaling up.
13. **Adversarial critic filtering:** an independent policy/domain critic screens worker output; escalate to a human only on disagreement.

### Move 4: Escalate (Irreversible × Judgment Call)
14. **Out-of-order execution + batched decision inbox:** park only the blocked dependency; clear structured contrast cards in short batches.
15. **Multi-human role & quorum routing:** route by authority/RACI, on-call availability, or four-eyes quorum.

16. **Stop and ask:** the agent halts and waits. This is the one chat gives you. Reserve it for rare, atomic, high-stakes ambiguity where nothing else can proceed safely.

---

## Step 3: Run the Anti-Pattern & Risk Check

Audit the proposed design for six failure modes:
- **Chat Conflation:** Are logs, artifacts, and approvals still sharing one scrolling stream?
- **Uncalibrated Self-Routing:** Is the model deciding its own blast radius without deterministic policy ceilings?
- **Orphaned Accountability:** Does every `Act` rule have a named human policy owner?
- **Approval Fatigue & Oversight Paradox (Bainbridge):** Are high-stakes prompts passive *"Looks good? [Approve]"* confirmations instead of contrast-first cards (options, trade-offs, diffs)?
- **Stated-vs-Revealed Drift:** Is Upfront Pre-Flight being misapplied to taste/aesthetic choices that belong in `Show`?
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
4. **Decision Quality Metrics:** How the team will verify decisions got *better*, not just faster (reversal/override rate, post-decision incident rate, ratio of time spent on judgment vs. context digging).
5. **Autonomy Graduation Roadmap:** Day 1 (Shadow Mode + Policy Envelopes) -> Month 3 (Earned Autonomy + Learned Precedent + Sampling).
