# Design Principles: Hazrat-Raven Dashborg

1. **Discovery Over Configuration** — Repos appear because they exist, not pre-listed
2. **Surgical Efficiency** — No wasteful traversals; respects 2.4TB home constraint
3. **Source of Truth** — Projection only; never invents state; queries source on cache expiry
4. **Three Interfaces** — Agent (compact JSON), local (HTML), network (REST API)
5. **Evidence-Based** — Every claim includes coordinates: source, timestamp, reference, confidence
6. **Successor Context** — Work captured for next instance via AGRAJAG1 handoff
7. **Change-Gated Updates** — Event-driven, not polling

The dashborg is an observability tool that respects efficiency, truth, and successor learning.
