# Day 08 - Case Study 1: Typeahead / Autocomplete

> **Phase:** Phase 5: Core Case Studies | **Target Time:** 1.5–2 hours

## 1. Today's Goal
Run a full 45-minute solo **RADIO** simulation on **Typeahead / Autocomplete**, then compare with the reference walkthrough.

## 2. Solo Simulation (45 mins — Before Reading the Solution!)
Set a 45-minute timer and sketch on paper/Excalidraw:
- **R (6m):** Clarify functional + non-functional requirements.
- **A (8m):** Component hierarchy, controller hook, cache, fetcher.
- **D (6m):** State shape + LRU cache structure.
- **I (6m):** HTTP endpoint + Component props API.
- **O (15m):** Debounce, `AbortController`, ARIA `combobox`, XSS-safe highlighting.

## 3. Reference Walkthrough
Read and compare: [Case Study 1: Typeahead / Autocomplete](../08-CASE-STUDIES-AND-MOCKS/01-Typeahead-Autocomplete.md)

## 4. Self-Check
Did you remember:
- [ ] Race condition handling (`AbortController` or `requestId`)?
- [ ] `aria-activedescendant` + `ArrowUp`/`ArrowDown`/`Escape`?
- [ ] Safe match highlighting without `innerHTML`?
