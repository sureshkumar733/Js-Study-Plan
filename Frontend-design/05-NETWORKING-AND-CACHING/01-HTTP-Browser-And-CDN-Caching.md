# 01 - HTTP, Browser Caching & CDN Strategy

## 1. HTTP/2 & HTTP/3 Benefits for Frontend

- **HTTP/1.1:** Max ~6 TCP connections per domain → Head-of-Line (HoL) blocking; required domain sharding and CSS sprites.
- **HTTP/2:** **Multiplexing** over a single TCP connection (many parallel requests) + header compression (HPACK). Still has TCP-level HoL blocking on packet loss.
- **HTTP/3 (QUIC):** Runs over UDP → zero TCP HoL blocking, faster connection setup (0-RTT/1-RTT), better on flaky mobile networks.

---

## 2. Browser Caching Headers (Know These Cold)

| Asset Type | Recommended `Cache-Control` | Why |
|------------|-----------------------------|-----|
| **JS / CSS / Fonts with content hash** (`app.8f3a1c.js`) | `public, max-age=31536000, immutable` | Cached for 1 year; filename changes whenever content changes |
| **HTML (`index.html`)** | `no-cache` (or `max-age=0, must-revalidate`) | Browser always checks server/CDN with `ETag` before using cached HTML, ensuring users get new hashed JS bundles |
| **API Responses (semi-dynamic)** | `private, max-age=60, stale-while-revalidate=300` | Serves cached data instantly for 60s; up to 300s serves stale while refreshing in background |
| **Sensitive User Data** | `no-store` | Never written to disk cache |

- **`ETag` / `If-None-Match`:** Server returns `304 Not Modified` (empty body) if the resource hasn't changed, saving bandwidth.

---

## 3. CDN (Content Delivery Network)

- **Static Assets & SSG/ISR HTML:** Served from Edge PoPs closest to the user → slashes TTFB.
- **Cache Busting:** Content-hashing filenames (`main.[hash].js`) avoids manual CDN purges for assets.
- **API Edge Caching:** Use `Vary` headers carefully (e.g., `Vary: Accept-Encoding`, never `Vary: Cookie` on public assets).
