# DriftLeash — Agentic Scope & Blast-Radius Workbench

Zero-backend, browser-based prototype for designing agent permission boundaries, stop criteria, and goal-drift blast radius before production rollout.

> **Prototype & Mock Caveat:** All trace replays, drift scores, and blast-radius estimates in this GitHub Pages prototype use simulated/mock fixtures by default. Local CSV/JSON uploads stay in your browser; nothing is transmitted to a backend.

## What It Models
- **Action Scope Tiers:** Separates read/research from draft, state mutation, and external side effects.
- **Horizon & Fan-Out Caps:** Stress-tests multi-step loops and sub-agent delegation for convergence vs. drift.
- **Charter & Handoff Export:** Produces an `agent_charter.json` snapshot for release reviews and governance gates.

## How It Connects to the Enterprise AI Product Triad
- **TokenomicsLab Org** (`megs2284/tokenomics-lab-for-pms`) — Models unit economics and margin levers.
- **EvalGate** (`megs2284/evalgate-ai-evals`) — Gates routing strategies, schema validity, and regressions.
- **PauseButton** (`megs2284/pausebutton-ai-guardrails`) — Enforces rollout gates, spend caps, and auditable `receipts.json`.
