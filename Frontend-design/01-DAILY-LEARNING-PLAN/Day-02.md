# Day 02 - Rendering Patterns, BFF & Micro-Frontends

> **Phase:** Phase 1: Framework & Architecture | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Master rendering tradeoffs (CSR, SSR, SSG, ISR, Streaming SSR, RSC), when to introduce a BFF or Micro-Frontends, and clean component API design.

## 2. Documentation to Read
- [Rendering Patterns (CSR, SSR, SSG, ISR, RSC)](../03-ARCHITECTURE-AND-RENDERING/01-Rendering-Patterns-CSR-SSR-SSG-ISR-RSC.md)
- [Micro-Frontends, BFF & Component APIs](../03-ARCHITECTURE-AND-RENDERING/02-Micro-Frontends-BFF-And-Component-APIs.md)

## 3. Hands-On Design Drill (30 mins)
Pick the best rendering strategy (and justify why in 2 sentences) for each:
1. A public SaaS marketing blog
2. An authenticated Jira-like Kanban board
3. An e-commerce product page with 100k SKUs
4. A personalized social media home feed

## 4. Interview Practice Questions
1. What is Hydration, and how does Selective Hydration improve INP?
2. When would you recommend a BFF (Backend-for-Frontend)?
3. Why should you avoid Micro-Frontends for a small 5-person team?

<details>
<summary>Quick Answers</summary>

1. Hydration attaches JS event listeners to SSR HTML. Selective Hydration splits the page with `Suspense` so interactive parts hydrate independently and prioritize user clicks.
2. When the frontend needs to aggregate multiple microservices into 1 request, trim heavy payloads for mobile, or keep auth secrets off the browser.
3. MFEs add deployment, versioning, and shared-dependency complexity; a single team moves faster with a modular Monorepo.
</details>
