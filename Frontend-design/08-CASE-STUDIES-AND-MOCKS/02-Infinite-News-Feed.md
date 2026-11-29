# Case Study 2: Infinite Social Media News Feed

> **Prompt:** Design a news feed (like Twitter/X, LinkedIn, or Instagram) supporting infinite scroll, likes/comments, and media.

## R — Requirements
- **Functional:** View feed of posts (text, images, video), infinite scroll, create post, like/bookmark optimistically, "New posts available" banner.
- **Non-Functional:** Smooth 60fps scrolling even after 500+ posts; fast LCP on initial load; SEO optional (SSR for public profiles, CSR/SSR hybrid for logged-in feed).

## A — Architecture
- **Rendering:** SSR/Streaming SSR for first 10 posts (fast LCP) → hydrate into CSR for infinite scroll & interactions.
- **Feed Pipeline:** `[ VirtualizedFeedList ]` ← `[ Normalized Store ]` ← `[ Cursor Paginator / SWR Cache ]` ← `[ BFF /feed ]`

## D — Data Model (Normalized)
```ts
interface FeedStore {
  posts: Record<string, Post>;
  users: Record<string, User>;
  feedIds: string[];
  cursor: string | null;
  hasMore: boolean;
}
```

## I — Interface / API
- `GET /api/feed?cursor=abc123&limit=20` → `{ posts, users, nextCursor, hasMore }`
- `POST /api/posts/:id/like` → `{ liked: boolean, likeCount: number }`

## O — Optimizations & Deep Dive
1. **Cursor Pagination (not Offset):** Prevents duplicate/skipped posts when new posts are inserted at the top of the feed.
2. **List Virtualization:** Use dynamic-height windowing (`ResizeObserver` + `IntersectionObserver` sentinel at bottom to trigger next page fetch 2–3 viewports early).
3. **Optimistic Likes:** Immediately toggle `liked` & increment `likeCount`; rollback + toast on API error.
4. **Media & CLS:** Server returns `width` & `height` (or `aspectRatio`) for every image/video so we reserve exact layout space before loading (**CLS = 0**). Use BlurHash placeholders and `loading="lazy"` for below-the-fold media.
5. **Freshness:** Poll or use SSE every 30–60s to show a *"Show 5 new posts"* pill instead of auto-jumping the user's scroll position.
