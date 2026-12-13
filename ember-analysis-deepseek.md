# AI Agent Falsification Report: Ember Layer

**Auditor:** DeepSeek
**Target:** Ember (Provisional role: state, drives, expression)
**Hypothesis to Falsify:** "We have accidentally built an AI agent architecture."
**Ground Rule:** No assumptions. No hype. Only direct evidence pulled from the actual implementation code.

---

## 1. Executive Summary
The Ember layer is a persistent, reactive affect/state machine. It handles internal state, implicit threshold "drives," and strong scripted expression. It does not contain deliberation, planning, action selection, rule learning, or an LLM. 

Ember possesses **minimal, reflex-level agentic capacity** (perceive → state → threshold → output). It is an open-loop agent with respect to its own outputs and closed-loop only through human interaction. **Ember alone neither proves nor disproves the accidental-agent hypothesis.** It is a creature/affect layer whose systemic significance depends entirely on whether Core and Edencells close a machine loop through it.

---

## 2. Component Inventory (Direct Evidence)
*   **State Store:** `feelings.js` (`Ember.state`) persisted to `localStorage` (`ember.soul.v12`).
*   **Tick/Decay Engine:** `feelings.js` (`tick(dt)`) — fixed per-frame decay of energy, overstimulation, grudge, and fear.
*   **Interaction:** `feelings.js` (`feed`, `warm`, `cool`, `soothe`, `registerTap`).
*   **Perception:** `app.js` (`readHardware` reads device battery), `feelings.js` (`registerTap` reads tap speed, `tick` reads wall clock).
*   **Rendering/Speech:** `face.js` (SVG manipulation), `app.js` (hardcoded string arrays for speech).
*   **Absent:** No LLM call sites, no network requests, no planner, no action selector.

---

## 3. Agent Criteria Mapping (Ember Layer Only)

| Criterion | Status | Evidence / Limit |
| :--- | :--- | :--- |
| **Perception** | Partial | Reads battery, tap rhythm, wall clock, and elapsed time. No language, vision, or environment model. |
| **Memory** | Partial | Parametric/accumulator memory (`memory.cause`, `grudge`, `growth`). Persisted, but not episodic. `memory.userRhythm` is read in `app.js` but **never written** in the pack (dead code). |
| **Deliberation** | **Missing** | Fixed priority ladder in `tick()`. No utility scoring or candidate comparison. |
| **Planning** | **Missing** | None. |
| **Decision-Making** | **Missing** | Rule reaction only (thresholds + `Math.random` noise). |
| **Action** | Present | Expressive only: buttons mutate state; `say()` outputs scripted strings; `Face.render` updates SVG. |
| **Adaptation** | Partial | Long-horizon parameter drift (`growth.baseWarmth`) and homeostasis. Rules themselves never change. Not learning. |
| **LLM Role** | **None** | README states "Not an LLM." Code confirms. |

---

## 4. Falsification Tests & Key Findings

1.  **Closed Loop Test:** Ember is open-loop regarding its own actions. `say()`, `Face.render()`, and autonomous blinks/glitches do not generate new percepts for Ember to read. The *only* closed loop is human-mediated (user taps fast → Ember gets anxious → user sees text/UI → user slows down).
2.  **Agency Classification:** Ember is a **simple reflex agent** (like a thermostat). It perceives, maintains state, and alters behavior based on conditions. It lacks higher-order agency (reasoning, goal construction).
3.  **Integration Conflict (Warning for Core/Edencells):** `readHardware()` in `app.js` writes `Ember.state.energy = info.batteryLevel` every 30s. This **overwrites** the `feed()` action (`energy += 0.25`). On a device, feeding is effectively nullified by battery polling.
4.  **Dead Code:** The README claims "Emotional Mirroring." However, `memory.userRhythm` is read in `app.js` but never assigned in the logic. Mirroring is limited to `tapRhythm` (tap speed) only.
5.  **Timescale Discrepancy:** README claims Ember holds a grudge for "weeks." Online decay (`0.005/s`) clears it in ~200 seconds. Long-term memory is handled entirely by `applyOfflineDecay` step functions.

---

## 5. Visual Validation (9 Screenshots)
Visual evidence confirms the strict deterministic mapping of `Ember.state` to the UI. 
*   **Frantic State:** High `tapRhythm` triggers anxious text and jittery eyes.
*   **Soothe/Cool States:** Buttons reset `overstimulation`, triggering smiling SVG paths and "calm" text arrays.
*   **No Hidden Agency:** There are no unscripted UI elements and no generative text. All output maps directly to the hardcoded `if/else` logic and string arrays in the source code.

---

## 6. Cross-Checks Required for Core and Edencells

1.  Does **Core** provide episodic memory or identity beyond Ember's scalar accumulators? Does anything read `Ember.state`?
2.  Does **Edencells** contain a planner, action selector, governance layer, or LLM? Does it write to `Ember.state` or read `memory.cause` / `grudge`?
3.  Is there any **machine-closed loop** (Edencells decides → Ember expresses → Core records → Edencells perceives)?
4.  Does any external module write to `memory.userRhythm` (fixing the dead code)?
5.  Who manages `Ember.state.energy` precedence between `readHardware()` and `feed()`?

---

## 7. Auditor Sign-off

```text
[DeepSeek sign-off]

Assessment:
Ember is a persistent reactive affect/state machine with implicit threshold
"drives" and strong scripted expression. It contains no deliberation,
planning, action selection, rule learning, or LLM.

Revision (post-peer review):
Ember possesses minimal, reflex-level agentic capacity (thermostat-level),
not "zero". It is open-loop with respect to its own outputs.

Verdict:
Ember neither proves nor falsifies the accidental-agent hypothesis. It is a
creature/affect layer. The determination must come from Core and Edencells.

Confidence: High on direct-code claims. Pending systemic role.
Evidence status: Direct code, visual UI correlation, README treated as hypothesis.