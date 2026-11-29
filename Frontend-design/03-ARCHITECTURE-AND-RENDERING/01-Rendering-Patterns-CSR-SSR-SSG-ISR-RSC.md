# 01 - Rendering Patterns (CSR, SSR, SSG, ISR, Streaming, RSC)

Choosing the right rendering strategy is one of the most common early decisions in a Frontend System Design interview.

## 1. Comparison Matrix

| Strategy | Where HTML is Built | TTFB | LCP | SEO | Best For |
|----------|---------------------|------|-----|-----|----------|
| **CSR** (Client-Side) | Browser (via JS) | Fast (empty shell) | Slower (wait for JS + API) | Poor/Harder | Auth-gated dashboards, internal tools, Figma-like apps |
| **SSR** (Server-Side) | Server per request | Slower (server computes) | Fast (HTML ready) | Excellent | Personalized dynamic pages, e-commerce, news feeds |
| **SSG** (Static Site) | Build time | Very Fast (CDN) | Very Fast | Excellent | Blogs, docs, marketing landing pages |
| **ISR** (Incremental Static) | Build time + background revalidation | Very Fast (CDN) | Very Fast | Excellent | E-commerce product pages, catalogs with thousands of items |
| **Streaming SSR** | Server chunks (`Suspense`) | Fast (shell first) | Fast | Excellent | Heavy pages where slow widgets shouldn't block the shell |
| **RSC** (React Server Components) | Server (zero JS shipped for server components) | Fast | Fast | Excellent | Content-heavy apps wanting smaller client JS bundles |

---

## 2. Key Mechanics to Explain in Interviews

### Hydration & Selective Hydration
- **Hydration:** After SSR sends HTML, the browser downloads JS, runs the component tree, and attaches event listeners to make the DOM interactive.
- **Problem:** Full-page hydration is a single long task that can freeze input (**bad INP**).
- **Solution:** **Selective Hydration** (React `Suspense` boundaries hydrate independently and prioritize whichever boundary the user clicks) or **Islands Architecture** (only interactive widgets ship JS; static content ships zero JS).

### Hybrid Rendering (Per-Route Strategy)
Modern apps rarely use one mode everywhere:
- `/` (Landing) → **SSG**
- `/products/[id]` → **ISR** (revalidate every 60s)
- `/cart` or `/checkout` → **SSR** or **CSR** (personalized, no SEO needed)
- `/admin` → **CSR**

---

## 3. "Say This in the Interview"

> *"Because this is a public-facing product page where SEO and LCP directly impact conversion, I'll use **ISR** (or **SSR with CDN caching**) for the initial HTML shell, and **CSR** for personalized interactive parts like the user's cart and live inventory badge."*
