# 01 - The RADIO Framework & 45-Minute Interview Playbook

In a Frontend System Design interview, interviewers evaluate **structured thinking, tradeoff awareness, and frontend depth**—not whether you memorize a single "correct" diagram. The **RADIO** framework keeps you on track for 45 minutes.

## 1. The 45-Minute Time Budget

| Step | Phase | Time | Goal |
|------|-------|------|------|
| **R** | Requirements Exploration | 5–7 min | Clarify scope, users, devices, and constraints |
| **A** | Architecture (High-Level) | 8–10 min | Draw boxes: UI components, state store, cache, BFF/APIs |
| **D** | Data Model | 5–7 min | Define client state shape, normalized entities, local storage |
| **I** | Interface / API | 5–7 min | Define REST/GraphQL/WS contracts and component props |
| **O** | Optimizations & Deep Dive | 12–15 min | Performance, caching, a11y, security, edge cases |

---

## 2. Step-by-Step Breakdown

### R — Requirements
Split into **Functional** (what the user can do) and **Non-Functional** (how it should behave):
- *Functional:* Core user flows (e.g., "Search, select item, keyboard navigation"). Explicitly agree on what is **out of scope** (e.g., "Auth and analytics are out of scope").
- *Non-Functional:* Target devices (mobile/desktop), offline support, SEO importance, real-time latency, accessibility (WCAG AA), scale (100 vs 100,000 items).

### A — Architecture
Sketch the **Client-Side Architecture** clearly:
```
[ UI Components ] ---> [ State / Store Layer ] ---> [ Network / Cache Layer ] ---> [ BFF / Backend ]
        ^                        |                             |
        +---- Subscriptions -----+------ IndexedDB / SW -------+
```
- Identify **Server State** vs **Client UI State** vs **URL State**.
- Decide rendering strategy (CSR vs SSR vs Hybrid).

### D — Data Model
- Define TypeScript interfaces for **entities** (e.g., `Post`, `User`, `Message`) and **UI state** (e.g., `activeId`, `isLoading`, `error`).
- Prefer **normalized** shapes (`Record<ID, Entity>` + `ids: ID[]`) over deeply nested arrays when items update frequently.

### I — Interface / API
- Specify endpoints, HTTP methods, query params (e.g., cursor pagination: `?cursor=abc&limit=20`), and response payloads.
- For UI libraries/widgets (like a Modal or Typeahead), define the **component public API** (props, callbacks, slots).

### O — Optimizations & Deep Dive
Proactively bring up 2–3 high-impact areas before the interviewer asks:
- **Performance:** Virtualization, debouncing, code splitting, Core Web Vitals (LCP, INP, CLS).
- **Networking:** `AbortController` for race conditions, SWR caching, optimistic updates.
- **Reliability & UX:** Error boundaries, skeleton loaders, offline queue, keyboard navigation & ARIA.

---

## 3. What Interviewers Look For (Signal Checklist)

- **Drive the conversation:** Don't wait silently for prompts; propose a plan and ask "Does this scope look good?"
- **State tradeoffs explicitly:** "I'm choosing Cursor pagination over Offset because new items are inserted at the top, which would cause duplicates with Offset."
- **Think about failure modes:** Network drops, slow 3G, stale responses arriving out of order, huge lists freezing the main thread.
