# 02 - Micro-Frontends, BFF & Component API Design

## 1. Backend-for-Frontend (BFF)

A **BFF** is a thin server layer dedicated to the frontend's needs, sitting between the browser and microservices.

**Why mention BFF in interviews?**
- **Aggregation:** Combines 4–5 microservice calls into 1 HTTP request (reduces mobile RTT latency).
- **Payload Shaping:** Strips unused fields, reducing JSON size over slow networks.
- **Security:** Keeps API keys/secrets off the client and translates `HttpOnly` session cookies into internal tokens.

---

## 2. Micro-Frontends (MFE)

Splitting a large frontend into independently deployable apps owned by different teams.

| Approach | How It Works | Pros | Cons |
|----------|--------------|------|------|
| **Build-time (NPM packages)** | Shared as versioned packages | Simple, type-safe | Requires full rebuild/redeploy of host |
| **Runtime (Module Federation)** | Webpack/Vite loads remote JS bundles dynamically | Independent deploys, shared deps | Version mismatch risks, runtime complexity |
| **Iframes** | Hard isolation per sub-app | Zero CSS/JS leakage | Poor UX (routing, modals, responsiveness, a11y) |
| **Web Components** | Custom elements (`<checkout-widget>`) | Framework-agnostic | Styling/SSR friction |

**Rule of Thumb:** Only propose Micro-Frontends when the prompt mentions **multiple independent teams** or **legacy migration**. For a single team, a **Monorepo** (modular monolith) is simpler and faster.

---

## 3. Designing Clean Component APIs

When designing a reusable UI system (e.g., Modal, Select, DataGrid):
1. **Controlled vs Uncontrolled:** Support both `value` + `onChange` (controlled) and `defaultValue` (uncontrolled) for flexibility.
2. **Compound Components:** `<Select><Select.Trigger /><Select.List /></Select>` avoids "prop explosion" (20+ boolean/config props).
3. **Headless UI / Render Props / Hooks:** Separate state & accessibility logic (`useCombobox()`) from visual styling so consumers can customize markup freely.
