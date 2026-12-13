# AI Agent Falsification Report: Core Layer

**Auditor:** DeepSeek
**Target:** Core (Provisional role: memory and identity)
**Hypothesis to Falsify:** "We have accidentally built an AI agent architecture."
**Ground Rule:** No assumptions. No hype. Only direct evidence pulled from the actual implementation code.

---

## 1. Executive Summary
The Core layer is an explicit, deliberately engineered **Multi-Agent System (MAS) governance framework**. It implements weighted voting, outcome-based reputation (learning), episodic memory recording, and state persistence. 

However, the system is **not yet an AI agent system**. The "councillors" (Solon, Lumen, Vertex, Prism, Ripple) are hardcoded procedural heuristics, not LLMs or neural networks. Furthermore, Core is currently completely siloed from the Ember layer; it does not read or write to Ember's state, nor does it resolve Ember's flagged integration bugs. 

**Core is an Agent Architecture, but currently lacks AI inhabitants. The accidental-agent hypothesis remains unresolved.**

---

## 2. Component Inventory (Direct Evidence)
*   **Agent Identities:** `core/council.js` (`DEFAULT_COUNCIL`). Defines 5 immutable councillor roles.
*   **Arbitration Engine:** `core/voting.js` (`tallyVotes`, `determineOutcome`). Handles weighted voting and tie-breaking.
*   **Learning/Reputation Engine:** `core/reputation.js` (`updateReputation`, `recalculateWeights`). Adjusts agent influence based on evaluated real-world outcomes (not just popular votes).
*   **Memory Recorder:** `core/memory.js` (`recordMemory`). Bounded arrays (max 100) for observations, decisions, outcomes, patterns, and hypotheses.
*   **Persistence:** `core/storage.js` (`saveState`, `loadState`). Uses `localStorage` key `edencell_council_v1.0`.
*   **Testbeds:** `tests/maze/`, `tests/railway/`. Environments where the council operates.
*   **Absent:** No LLM call sites, no neural networks, no cognitive reasoning engine.

---

## 3. Agent Criteria Mapping (Core Layer Only)

| Criterion | Status | Evidence / Limit |
| :--- | :--- | :--- |
| **Perception** | Partial | Receives structured environment data (e.g., `getAvailableMoves()` in Maze). Cannot parse raw environments. |
| **Memory** | **Yes** | `memory.js` implements episodic recording (`observations`, `decisions`). Persisted via `storage.js`. |
| **Deliberation** | **Yes (Structural)** | Councillors "debate" via weighted votes. The system tallies disagreement. |
| **Planning** | **Missing** | Evaluates only the *current* step. No multi-step sequence construction or tree search. |
| **Decision-Making** | **Yes** | `determineOutcome()` selects the highest weighted vote. |
| **Action** | Present | Testbeds apply the decision to the environment (e.g., moving the avatar). |
| **Adaptation** | **Yes** | `reputation.js` modifies agent `weight` based on real-world outcomes. |
| **LLM Role** | **None** | All "agents" are deterministic procedural scripts. |

---

## 4. Falsification Tests & Key Findings

1.  **The "Accidental" Test:** The hypothesis assumes we *accidentally* built an agent architecture. The code and `README.md` prove this was **deliberate**. The author explicitly built a "constitutional governance framework" for a "council of perspectives." 
2.  **The "AI" Test:** While the *architecture* is built for agents, the *inhabitants* are currently "dumb" heuristics. In `tests/maze/index.html`, "Vertex" simply does `Math.abs(x - goal.x) + Math.abs(y - goal.y)`. In `tests/railway/src/ui.js`, votes are hardcoded. They are if/else scripts, not AI.
3.  **The Closed Loop Test:** Core closes a feedback loop *within* its own testbeds (Council votes → Maze moves → Council votes again). However, it is **completely disconnected** from Ember. 
4.  **The Ember Cross-Check (Silos Confirmed):** 
    *   Core uses storage key `edencell_council_v1.0`. Ember uses `ember.soul.v12`. No shared state.
    *   Core does not write to `memory.userRhythm` (Ember's dead code remains dead).
    *   Core does not arbitrate the `readHardware()` vs. `feed()` conflict. 

---

## 5. Classification
> **Core = Explicit Multi-Agent System (MAS) Governance Framework**
> *Current Inhabitants: Procedural Heuristics (Not AI)*

Not an AI agent on its own. It is an architectural scaffold. The determination of whether this is an "AI agent architecture" depends entirely on whether **Edencells** provides the cognitive/LLM layer to power the councillors, and the "glue" to connect Core to Ember.

---

## 6. Auditor Sign-off

```text
[DeepSeek sign-off — Core Layer]

Assessment:
Core is a deliberate Multi-Agent System (MAS) governance framework. It 
implements weighted voting, outcome-based reputation (learning), episodic 
memory, and persistence. It is not "accidental."

Revision/Key Finding:
1. The "agents" (Solon, Lumen, etc.) are hardcoded procedural heuristics, 
   not AI/LLMs.
2. Core is completely disconnected from Ember. There is no shared state, 
   no cross-module loop, and none of Ember's integration bugs are fixed.

Verdict:
Core is an Agent *Architecture*, but not yet an AI Agent system. The final 
determination depends entirely on Edencells. If Edencells acts as the "glue" 
(providing LLM cognition to the councillors and wiring Ember to Core), the 
hypothesis survives. If Edencells is also siloed, the hypothesis is falsified.

Confidence: High.
Evidence status: Direct code. 