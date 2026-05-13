# Barry Zhang

**Infrastructure Intelligence · Causal Systems · Cloud Architecture**  
Shenzhen, China

---

I build systems that turn ambiguous failures into deterministic decisions.

Most infrastructure tools tell you *what* broke.  
I build systems that tell you *why* — and *who* (if anyone) is actually responsible.

---

## Current Work

**[RootLens](https://github.com/zhangbin0027/rootlens)** — Open-source causal decision engine for CI failure triage

> In large-scale CI systems, 30–40% of failures incorrectly blame the developer.  
> RootLens reduces that to **0%** through deterministic causal reasoning — not ML guessing.

- Three-gate architecture: Q1 (change state) → Q1.5 (infrastructure impossibility) → Q2 (file intersection)
- Ships as a Python package: `pip install rootlens`

---

## Engineering Philosophy

> "The correct answer to 'I don't know' is ESCALATE — not a guess."

I prefer systems that admit uncertainty over systems that confidently produce wrong answers.  
Deterministic where possible. Probabilistic only where necessary. Always auditable.
