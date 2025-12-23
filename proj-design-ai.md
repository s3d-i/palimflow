## 0) Executive intent (TL;DR)

**What you’re really building:**  
A **learning interface** that makes **authentic human progress visible** by 1) capturing high‑fidelity traces of how a person reads and writes, 2) **separating** those human traces from AI artifacts at the data and process layers, and 3) organizing work around **question‑centered “plateaus”** generated from the human trace (not from raw documents). The loop is: **Deep Read → Blind Write → Minimal AI Questions (Plateaus) → Return & Iterate (Palimpsest).**

**Who it’s for (initially):**  
Researchers, grad students, analysts, and self‑directed learners who already read deeply and care about provenance, not general productivity users.

**Why it matters:**  
Traditional notes become commodity noise in the LLM era. **Only your irreducible human trace** remains defensible and meaningful.

---

## 1) Key product claims → concrete mechanisms

| Claim                                                              | Mechanism (what the system actually does)                                                                                                                        | Evidence you’ll accept (how we know it works)                                                             |
| ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Human progress should be visible.**                              | Record reading and writing **event traces** (highlights, “lowlights”, scroll/dwell, pauses, edits) with timestamps; visualize **iteration‑to‑iteration change**. | Pre/Post **Blind‑Write Quality** gains; reduced **AI‑dependency**; user‑rated insight gain per iteration. |
| **AI vs Human must be clearly separated.**                         | **Provenance ledger:** every object tagged `origin={human                                                                                                        | AI}`, plus **AI prompt/response hashes**; UI always shows origin.                                         |
| **Process‑level transparency, not decorative “chain of thought.”** | **Deterministic workflow gates:** read‑only deep reading; enforced **Blind Write** (no source view); AI only enters after human output.                          | Event logs show rule adherence; users can replay decisions end‑to‑end.                                    |
| **Minimal, precise AI (entropy reduction).**                       | **Question Generator** capped (e.g., ≤5 plateaus), each question links to human traces and doc spans; no free‑form AI essays.                                    | Users select ~1–2 plateaus and report **less overwhelm** vs. baselines.                                   |
| **Every action has cost.**                                         | Friction by design: e.g., entering AI phase consumes a “step”; switching contexts is logged; **copy/paste** is visible.                                          | Lower context‑switch rate; higher **cohesion** scores in Blind Writes.                                    |
| **Difference over repetition (反 spaced repetition).**              | The system highlights **what changed** across iterations (attention shifts, edits, question drift); AI **indexes repetitions** automatically.                    | Iteration deltas predict Blind‑Write gains better than raw time‑on‑task.                                  |

---

## 2) System dynamics (stocks, flows, feedback)

- **Stocks:** Source documents; Human Trace (H‑Trace); AI Artifacts; Plateau Map.
    
- **Flows:** Reading events → Blind‑Write text → AI questions → New reading focus.
    
- **Feedback:** Visible **delta** between iterations reduces “meaning anxiety,” which increases willingness to do another loop, which produces better deltas.
    

**Invariants (do not break):**

1. AI never writes into the Human Trace. 2) Blind‑Write happens before any AI suggestion. 3) Provenance is **first‑class** (shown, filterable, exportable).
    

---

## 3) Core user loop (what the user actually does)

1. **Deep Reading (Linear) — no note‑taking.**
    
    - Can **highlight** and **lowlight** (explicit disinterest).
        
    - All micro‑events recorded (scroll, dwell, selection, app focus).
        
2. **Blind Synthesis (Linear).**
    
    - User writes **from memory**; no source visible.
        
    - We log pauses, revisions, aborts; copy/paste is marked.
        
3. **AI‑Mediated Reflection (Rhizomatic).**
    
    - System proposes **≤5 questions** (“plateaus”), each anchored to: (a) Blind‑Write fragments, (b) specific doc spans, (c) notable H‑Trace signals (e.g., long dwell + lowlight conflict).
        
    - User **chooses** one or none; can jump between plateaus.
        
4. **Return (Palimpsest).**
    
    - User re‑reads; the UI overlays **previous traces**; user may flip **trace layers** on/off.
        
    - Loop continues until user stops; **delta views** summarize evolution.
