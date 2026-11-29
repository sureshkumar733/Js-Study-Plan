# 00 - Master Frontend System Design Roadmap

Your central navigation hub for mastering Frontend System Design and passing senior/mid-level frontend architecture interviews.

## Overview & Schedule

- **Total Duration:** 14 Days (2-Week Intensive Sprint)
- **Daily Target:** 1.5–2 hours/day
- **Revision / Mock Days:** Day 7 (Mid-Sprint Review) & Day 14 (Full Timed Mock)

## Phase-Wise Distribution

| Phase | Days | Focus |
|-------|------|-------|
| Phase 1: Framework & Architecture | Days 1–2 | RADIO Playbook, Scoping, Rendering (CSR/SSR/SSG/ISR/RSC), Micro-Frontends, BFF |
| Phase 2: State, Data & Networking | Days 3–4 | Normalization, Optimistic UI, Pagination, Real-Time (SSE/WS), HTTP Caching, Offline-First |
| Phase 3: Performance, Security & A11y | Days 5–6 | CRP, Core Web Vitals (LCP/INP/CLS), Virtualization, XSS/CSRF/CSP, ARIA, i18n, RUM |
| Phase 4: Mid-Sprint Consolidation | Day 7 | Architecture & Tradeoffs Drill + Weak Areas Review |
| Phase 5: Core Case Studies | Days 8–11 | Typeahead, Infinite Feed, Real-Time Chat, Large Data Grid, Collaborative Board, E-Commerce |
| Phase 6: Advanced Case Studies & Mock | Days 12–14 | Video Feed/Carousel, Toast/Modal Manager, Full 45-Min Timed Mock Interview |

## Master 14-Day Plan

| Day | Phase | Topics | Documentation | Practice Drill | Status |
|-----|-------|--------|---------------|----------------|--------|
| [Day 01](01-DAILY-LEARNING-PLAN/Day-01.md) | Phase 1 | RADIO Framework, 45-Min Pacing, Scoping & Frontend Math | [RADIO Framework](02-INTERVIEW-FRAMEWORK/01-RADIO-Framework-And-Playbook.md), [Scoping & Math](02-INTERVIEW-FRAMEWORK/02-Scoping-Requirements-And-Frontend-Math.md) | Scope a Dashboard & calculate payload/FPS budget | [ ] |
| [Day 02](01-DAILY-LEARNING-PLAN/Day-02.md) | Phase 1 | CSR/SSR/SSG/ISR/RSC, Micro-Frontends, BFF, Component APIs | [Rendering Patterns](03-ARCHITECTURE-AND-RENDERING/01-Rendering-Patterns-CSR-SSR-SSG-ISR-RSC.md), [Micro-Frontends & BFF](03-ARCHITECTURE-AND-RENDERING/02-Micro-Frontends-BFF-And-Component-APIs.md) | Choose rendering strategy for 5 app types | [ ] |
| [Day 03](01-DAILY-LEARNING-PLAN/Day-03.md) | Phase 2 | State Normalization, FSM, Optimistic UI, Pagination, SSE vs WS | [State Modeling](04-STATE-AND-DATA-LAYER/01-State-Modeling-Normalization-And-FSM.md), [Optimistic & Real-Time](04-STATE-AND-DATA-LAYER/02-Optimistic-UI-Pagination-And-Real-Time.md) | Normalize nested API response & design rollback | [ ] |
| [Day 04](01-DAILY-LEARNING-PLAN/Day-04.md) | Phase 2 | HTTP/2-3, `Cache-Control`, `ETag`, CDN, `AbortController`, Service Workers | [HTTP & CDN Caching](05-NETWORKING-AND-CACHING/01-HTTP-Browser-And-CDN-Caching.md), [Resilience & Offline](05-NETWORKING-AND-CACHING/02-Request-Resilience-Service-Workers-And-Offline.md) | Design offline-first caching & retry policy | [ ] |
| [Day 05](01-DAILY-LEARNING-PLAN/Day-05.md) | Phase 3 | CRP, Core Web Vitals (LCP/INP/CLS), Code Splitting, Virtualization | [CRP & Web Vitals](06-PERFORMANCE-AND-UI-SCALE/01-Critical-Rendering-Path-And-Core-Web-Vitals.md), [Splitting & Virtualization](06-PERFORMANCE-AND-UI-SCALE/02-Code-Splitting-Virtualization-And-Assets.md) | Fix LCP/INP/CLS bottlenecks in a slow app | [ ] |
| [Day 06](01-DAILY-LEARNING-PLAN/Day-06.md) | Phase 3 | XSS, CSRF, CSP, Auth Storage, ARIA, Keyboard Nav, i18n, RUM | [Frontend Security](07-SECURITY-A11Y-AND-OBSERVABILITY/01-Frontend-Security-XSS-CSRF-Auth.md), [A11y, i18n & RUM](07-SECURITY-A11Y-AND-OBSERVABILITY/02-Accessibility-I18n-And-Observability.md) | Audit a modal & auth flow for security/a11y | [ ] |
| [Day 07](01-DAILY-LEARNING-PLAN/Day-07.md) | Phase 4 | Mid-Sprint Review: Tradeoffs Matrix & Concept Recall | All Phase 1–3 Docs | 10-question rapid-fire tradeoffs quiz | [ ] |
| [Day 08](01-DAILY-LEARNING-PLAN/Day-08.md) | Phase 5 | Case Study 1: Typeahead / Autocomplete | [Typeahead Autocomplete](08-CASE-STUDIES-AND-MOCKS/01-Typeahead-Autocomplete.md) | 45-min solo whiteboard + compare | [ ] |
| [Day 09](01-DAILY-LEARNING-PLAN/Day-09.md) | Phase 5 | Case Study 2: Infinite News Feed | [Infinite News Feed](08-CASE-STUDIES-AND-MOCKS/02-Infinite-News-Feed.md) | 45-min solo whiteboard + compare | [ ] |
| [Day 10](01-DAILY-LEARNING-PLAN/Day-10.md) | Phase 5 | Case Study 3: Real-Time Chat App & Case Study 4: Large Data Grid | [Real-Time Chat](08-CASE-STUDIES-AND-MOCKS/03-Real-Time-Chat-App.md), [Large Data Grid](08-CASE-STUDIES-AND-MOCKS/04-Large-Data-Grid-And-Dashboard.md) | Design WS queue + virtual table architecture | [ ] |
| [Day 11](01-DAILY-LEARNING-PLAN/Day-11.md) | Phase 5 | Case Study 5: Collaborative Board & Case Study 6: E-Commerce Storefront | [Collaborative Board](08-CASE-STUDIES-AND-MOCKS/05-Collaborative-Board-And-Editor.md), [E-Commerce](08-CASE-STUDIES-AND-MOCKS/06-Ecommerce-Storefront.md) | Design drag-drop state + SSR/ISR storefront | [ ] |
| [Day 12](01-DAILY-LEARNING-PLAN/Day-12.md) | Phase 6 | Case Study 7: Video Feed / Carousel & Case Study 8: Toast/Modal Manager | [Video Feed & Carousel](08-CASE-STUDIES-AND-MOCKS/07-Video-Feed-And-Image-Carousel.md), [Toast & Modal Manager](08-CASE-STUDIES-AND-MOCKS/08-Toast-Modal-And-Notification-Manager.md) | Design pub-sub portal + media preloader | [ ] |
| [Day 13](01-DAILY-LEARNING-PLAN/Day-13.md) | Phase 6 | Weak Areas Remediation & Deep-Dive Tradeoffs | [WEAK-AREAS-TRACKER.md](09-TRACKERS/WEAK-AREAS-TRACKER.md) | Re-sketch 2 weakest case studies from scratch | [ ] |
| [Day 14](01-DAILY-LEARNING-PLAN/Day-14.md) | Phase 6 | Final 45-Min Timed Mock Interview | Any Case Study (Blind Pick) | Strict 45-min RADIO simulation + self-grade | [ ] |

## Interview Readiness Criteria (Day 14)

You are interview-ready when you can:
1. Drive a 45-minute Frontend System Design interview using **RADIO** without prompting.
2. Articulate clear tradeoffs for **Rendering (CSR/SSR/SSG/RSC)**, **Real-Time (Polling/SSE/WS)**, **Pagination (Offset vs Cursor)**, and **Caching (`Cache-Control` / SWR / IndexedDB)**.
3. Sketch normalized state shapes, TypeScript API contracts, and component hierarchies cleanly.
4. Proactively address **Core Web Vitals (LCP, INP, CLS)**, **Accessibility (ARIA/keyboard)**, and **Security (XSS/CSRF/CSP)** in every design.
