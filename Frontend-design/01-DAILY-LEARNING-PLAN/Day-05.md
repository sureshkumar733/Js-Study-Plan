# Day 05 - Critical Rendering Path, Core Web Vitals & Virtualization

> **Phase:** Phase 3: Performance, Security & A11y | **Target Time:** 1.5–2 hours

## 1. Today's Learning Goal
Diagnose and fix **LCP**, **INP**, and **CLS** bottlenecks, implement list virtualization (windowing), and optimize bundles/images/fonts.

## 2. Documentation to Read
- [Critical Rendering Path & Core Web Vitals](../06-PERFORMANCE-AND-UI-SCALE/01-Critical-Rendering-Path-And-Core-Web-Vitals.md)
- [Code Splitting, Virtualization & Assets](../06-PERFORMANCE-AND-UI-SCALE/02-Code-Splitting-Virtualization-And-Assets.md)

## 3. Hands-On Design Drill (30 mins)
An e-commerce page has **LCP = 4.8s**, **INP = 420ms**, **CLS = 0.35**. Write 2 concrete fixes for each metric.

## 4. Interview Practice Questions
1. Why is `loading="lazy"` bad on the hero image?
2. How does List Virtualization handle **dynamic** row heights?
3. Why should animations use `transform` and `opacity` instead of `top`/`left`/`width`?

<details>
<summary>Quick Answers</summary>

1. It delays fetching the LCP element until layout/intersection runs; hero images need `fetchpriority="high"` and `<link rel="preload">`.
2. Estimate row heights initially, measure actual rendered heights with `ResizeObserver`, store cumulative offsets in a prefix-sum array, and binary-search `scrollTop` to find `startIndex`.
3. `transform` and `opacity` run on the GPU **Compositor** thread, skipping expensive Layout (Reflow) and Paint steps.
</details>
