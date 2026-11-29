# Day 01 - RADIO Framework & Frontend Capacity Math

> **Phase:** Phase 1: Framework & Architecture | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Learn how to structure any 45-minute Frontend System Design interview using the **RADIO** framework and estimate frontend budgets (FPS, payload, DOM nodes, storage).

## 2. Documentation to Read
- [RADIO Framework & Playbook](../02-INTERVIEW-FRAMEWORK/01-RADIO-Framework-And-Playbook.md)
- [Scoping Requirements & Frontend Math](../02-INTERVIEW-FRAMEWORK/02-Scoping-Requirements-And-Frontend-Math.md)

## 3. Hands-On Design Drill (30 mins)
**Prompt:** *"Design a web-based Analytics Dashboard."*
Do **not** design the full app yet—practice only **R (Requirements)** and **A (High-Level Architecture)**:
1. Write 5 clarifying questions you would ask the interviewer.
2. List 3 functional requirements and 3 non-functional requirements (scale, offline, INP/FPS).
3. Draw a 4-box architecture diagram (UI → State → Network/Cache → BFF).

## 4. Interview Practice Questions
1. How do you divide your 45 minutes in a Frontend System Design round?
2. Why is `localStorage` dangerous for large datasets?
3. What is the frame budget for 60fps, and what happens if a JS task exceeds 50ms?

<details>
<summary>Quick Answers</summary>

1. **R** (5–7m), **A** (8–10m), **D** (5–7m), **I** (5–7m), **O** (12–15m).
2. `localStorage` is **synchronous** (blocks the main thread) and capped at ~5MB per origin. Use `IndexedDB` for large/structured data.
3. `16.6ms` per frame at 60fps. Any JS task > 50ms is a **Long Task** that blocks input handling and degrades **INP**.
</details>
