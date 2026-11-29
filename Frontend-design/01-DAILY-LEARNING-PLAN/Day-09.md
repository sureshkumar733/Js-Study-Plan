# Day 09 - Case Study 2: Infinite Social Media News Feed

> **Phase:** Phase 5: Core Case Studies | **Target Time:** 1.5–2 hours

## 1. Today's Goal
Design a scalable **Infinite News Feed** handling 500+ posts, optimistic likes, media placeholders, and cursor pagination.

## 2. Solo Simulation (45 mins — Before Reading the Solution!)
Set a 45-minute timer using **RADIO**:
- Decide rendering strategy (SSR/Streaming vs CSR).
- Design a **normalized** store (`posts`, `users`, `feedIds`).
- Handle **Optimistic Likes** with rollback.
- Explain **Virtualization** + **CLS = 0** for images/videos.

## 3. Reference Walkthrough
Read and compare: [Case Study 2: Infinite News Feed](../08-CASE-STUDIES-AND-MOCKS/02-Infinite-News-Feed.md)

## 4. Self-Check
- [ ] Chose **Cursor** pagination over Offset (and explained why)?
- [ ] Included `IntersectionObserver` sentinel to prefetch before hitting bottom?
- [ ] Reserved image `aspect-ratio` / dimensions to prevent CLS?
