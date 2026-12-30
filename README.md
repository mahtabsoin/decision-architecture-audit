# Decision Architecture Audit

Companion open-source skill (`SKILL.md`) and visual kit for **Stop Asking Me Everything: 16 Ways to Decide With AI Agents**.

Chat conflates execution logs, artifacts, and human decisions into one blocking stream. This skill walks through your codebase or product workflow, sorts every human touchpoint into **Four Moves** (`Act`, `Show`, `Bound`, `Escalate`) and **16 ways to decide** (chat gives you only one of them, stop and ask), assigns policy-level accountability, checks for approval fatigue and the Oversight Paradox, and outputs a concrete non-chat Decision Router blueprint.

![Why chat fails parallel agents](assets/fig01_chat_vs_planes.png)

## 16 Ways to Decide, Sorted on a 2x2 Matrix

![16 ways to decide with agents](assets/fig02_sixteen_patterns.png)

![Where all 16 patterns sit](assets/fig03_decision_matrix.png)

## Accountability, Evolution, and Control

![Who owns a call nobody asked about?](assets/fig04_who_owns_it.png)

![Better models move decisions up](assets/fig03_decisions_move_up.png)

![Automation and control are not opposites](assets/fig06_automation_control.png)

## How to Use the Skill

Copy [`SKILL.md`](SKILL.md) into your agent's skills directory:

- **Antigravity / Gemini:** save as a custom skill or place in `.agent/skills/decision-architecture-audit/SKILL.md`
- **Claude Code:** place in `.claude/skills/decision-architecture-audit/SKILL.md`
- **Cursor / Codex / OpenClaw:** place in your workspace skills folder and reference `@decision-architecture-audit`

Then ask your agent:

> "Run a decision architecture audit on this codebase/workflow and propose a non-chat decision router."

## Credits

Built by [Mahtab Soin](https://mahtabsoin.com) in collaboration with Neon (Gemini) and Claude (Opus), cross-pollinating Human Factors & Aviation Automation, Mixed-Initiative HCI, Distributed Systems & CPU Architecture, and modern Agentic UX (2025–2026).
