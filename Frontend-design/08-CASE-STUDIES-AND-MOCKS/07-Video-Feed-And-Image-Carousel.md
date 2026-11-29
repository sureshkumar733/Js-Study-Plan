# Case Study 7: Video Feed & Image Carousel

> **Prompt:** Design a short-form video feed (like TikTok/Reels) or high-res image carousel with smooth swiping and zero buffering lag.

## R — Requirements
- **Functional:** Swipe/scroll between items, autoplay active video, mute/unmute, scrubber/controls, preload next/prev items.
- **Non-Functional:** Instant playback on swipe, low memory footprint (don't crash mobile Safari), adaptive quality on slow networks.

## A — Architecture
- **Active Window:** Render only **3–5 items** around `activeIndex` (`[i-1, i, i+1]`); unmount/destroy video decoders outside the window.
- **Visibility Controller:** `IntersectionObserver` (threshold `0.75`) detects which video is in focus → plays active, pauses others.

## D — Data Model
```ts
interface MediaFeedState {
  items: MediaItem[];
  activeIndex: number;
  isMuted: boolean; // browsers block autoplay with sound until user gesture!
  networkQuality: '4g' | '3g' | 'slow-2g';
}
```

## I — Interface / API
- `GET /api/videos?cursor=...&limit=10` → `{ items: [{ id, hlsManifestUrl, posterUrl, aspectRatio, duration }] }`

## O — Optimizations & Deep Dive
1. **Adaptive Bitrate Streaming (HLS / DASH):** Instead of a single 50MB `.mp4`, stream `.m3u8` chunks (2–4s segments) so the player auto-switches between 480p and 1080p based on bandwidth (`hls.js`).
2. **Smart Preloading:**
   - Active (`i`): Full playback.
   - Next (`i + 1`): Preload poster + first 1–2 video segments (`preload="metadata"` or prefetch manifest).
   - `i + 2` and `i - 2`: Unmount `<video>` element and revoke blob URLs to prevent OOM crashes on mobile.
3. **Autoplay Policy:** Browsers block unmuted autoplay. Start muted (`muted playsInline`) and persist unmute preference after the first user tap.
4. **Carousel Gestures:** Use CSS `scroll-snap-type: y mandatory` (or `x mandatory` for horizontal carousels) for native 60fps physics without heavy JS gesture math.
