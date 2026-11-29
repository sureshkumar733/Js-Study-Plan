# Case Study 6: E-Commerce Storefront & Checkout

> **Prompt:** Design a high-traffic e-commerce storefront (like Amazon/Shopify) with product listing, filters, product detail page, and cart.

## R — Requirements
- **Functional:** Search & faceted filtering, product detail page (PDP) with variants (size/color), add to cart, persistent cart across tabs/devices.
- **Non-Functional:** Top-tier SEO, **LCP < 2.5s**, **CLS < 0.1**, works on low-end mobile devices, secure checkout.

## A — Architecture
- **Hybrid Rendering:**
  - `/products/[slug]` (PDP): **ISR** (cached at CDN edge, revalidated on inventory/price change) for instant TTFB + SEO.
  - `/search` (PLP): **SSR** (dynamic query params) + **URL State** (`?color=red&sort=price_asc`).
  - `/checkout`: **CSR** (auth/payment, no SEO needed).

## D — Data Model
```ts
interface CartState {
  items: Record<string, { productId: string; variantId: string; qty: number; price: number }>;
  syncStatus: 'synced' | 'syncing' | 'error';
}
```

## I — Interface / API
- `GET /api/products?category=shoes&sort=price_asc&cursor=...`
- `POST /api/cart/items` → `{ variantId, qty }` (server is source of truth for final prices & stock!)

## O — Optimizations & Deep Dive
1. **Core Web Vitals:**
   - **LCP:** Preload hero product image (`<link rel="preload" as="image">`, `fetchpriority="high"`), inline critical CSS.
   - **CLS:** Explicit `aspect-ratio` on product cards & variant swatches; reserve height for price/promo banners.
   - **INP:** Keep PDP bundle small (SSR/RSC for reviews & description; lazy-load reviews modal/3D viewer).
2. **Cross-Tab Cart Sync:** Use `BroadcastChannel('cart-sync')` (or `storage` event) so adding an item in Tab A immediately updates the cart badge in Tab B.
3. **Image Optimization:** Serve `AVIF`/`WebP` via CDN image resizing (`?w=400&q=80`), `srcset` for DPR, `loading="lazy"` below the fold.
4. **Security:** Never trust client-side prices; use Stripe/payment-provider hosted iframes (PCI compliance) + strict CSP.
