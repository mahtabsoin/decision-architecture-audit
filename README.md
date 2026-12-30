# Decision Architecture Audit

An open-source agent skill (`SKILL.md`) for auditing human-in-the-loop workflows and eliminating the human decision bottleneck in parallel agentic systems.

Chat conflates execution logs, artifacts, and human decisions into one blocking stream. This skill walks through your codebase or product workflow, sorts every human touchpoint into **Four Moves** (`Act`, `Show`, `Bound`, `Escalate`) and **16 decision patterns** (chat gives you one of them, stop and ask), assigns policy-level accountability, checks for approval fatigue and the Oversight Paradox, and outputs a concrete non-chat Decision Router blueprint.

![Why chat fails parallel agents](assets/fig01_chat_vs_planes.png)

## 16 Patterns, Four Moves

![16 ways to decide with agents](assets/fig02_sixteen_patterns.png)

| Move | Reversibility × Clarity | Example |
|---|---|---|
| **1. Act** | Reversible × Clear rules | Keep the v1 fallback. Undo any time. |
| **2. Show** | Reversible × Judgment call | Pick from three pricing tables. |
| **3. Bound** | Irreversible × Clear rules | Email 10 accounts before 180. |
| **4. Escalate** | Irreversible × Judgment call | Shut off v1 API for customers. |

## How Decisions Evolve & Who Owns Them

![Better models move decisions up](assets/fig03_decisions_move_up.png)

![Who owns a call nobody asked about?](assets/fig04_who_owns_it.png)

## How to Use the Skill

Copy [`SKILL.md`](SKILL.md) into your agent's skills directory:

- **Antigravity / Gemini:** save as a custom skill or place in `.agent/skills/decision-architecture-audit/SKILL.md`
- **Claude Code:** place in `.claude/skills/decision-architecture-audit/SKILL.md`
- **Cursor / Codex / OpenClaw:** place in your workspace skills folder and reference `@decision-architecture-audit`

Then ask your agent:

> "Run a decision architecture audit on this codebase/workflow and propose a non-chat decision router."

## What the Audit Produces

1. **Bottleneck diagnosis:** where chat conflation and blocking approvals stall your workflows.
2. **Decision routing table:** every human touchpoint mapped to a Move (`Act` / `Show` / `Bound` / `Escalate`), specific pattern(s), policy owner, and circuit breaker.
3. **Non-chat UI spec:** concrete layouts for your Execution Canvas, Assumptions Ledger, and contrast-first Decision Inbox.
4. **Decision quality metrics:** reversal rate, incident rate, and ratio of time spent on judgment vs. digging for context.
5. **Autonomy graduation roadmap:** moving from Day 1 shadow mode and policy envelopes to earned autonomy.

## Credits

Built by [Mahtab Soin](https://mahtabsoin.com) in collaboration with Neon (Gemini) and Claude (Opus), cross-pollinating Human Factors & Aviation Automation, Mixed-Initiative HCI, Distributed Systems & CPU Architecture, and modern Agentic UX (2025–2026).
