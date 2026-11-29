# Case Study 3: Real-Time Chat Application

> **Prompt:** Design a web chat app (like Slack or WhatsApp Web) with channels/DMs, live messaging, and offline support.

## R — Requirements
- **Functional:** Channel/DM list with unread badges, send/receive text & attachments in real time, typing indicators, scroll-up for older history, offline message queue.
- **Non-Functional:** Sub-200ms message delivery, reliable ordering, survive page refresh/offline drops, accessible live announcements.

## A — Architecture
```
[ Sidebar (Channels) ]   [ MessageList (Virtualized) ]   [ Composer ]
          \                         |                        /
           +------------> [ Chat Store + IndexedDB ] <------+
                                    |
                     [ WebSocket Manager (Heartbeat + Queue) ]
```

## D — Data Model
```ts
interface Message {
  id: string;            // server ID once acked
  clientTempId: string;  // UUID generated on client for dedup & optimistic UI
  channelId: string;
  senderId: string;
  text: string;
  createdAt: number;
  status: 'sending' | 'sent' | 'failed';
}
```

## I — Interface / API
- **REST:** `GET /api/channels/:id/messages?beforeCursor=...&limit=50` (history)
- **WebSocket Events:**
  - Client → Server: `{ type: 'message.send', clientTempId, channelId, text }`, `{ type: 'typing.start', channelId }`
  - Server → Client: `{ type: 'message.new', message }`, `{ type: 'message.ack', clientTempId, serverId }`

## O — Optimizations & Deep Dive
1. **Optimistic Send + Deduplication:** Render message immediately with `status: 'sending'` and `clientTempId`. When server broadcasts `message.new` containing `clientTempId`, replace the temp entry instead of duplicating it.
2. **Offline Outbox (IndexedDB):** If WS is disconnected, persist unsent messages in IndexedDB and flush in FIFO order upon reconnect.
3. **WS Reconnection:** Exponential backoff + jitter (`1s, 2s, 4s...`), plus `GET /messages?afterCursor=lastSeenId` on reconnect to fill any missed gap.
4. **Bi-Directional Virtualization & Scroll Anchoring:** When loading older messages at the top, preserve scroll offset (`newScrollHeight - oldScrollHeight`) so the viewport doesn't jump.
5. **Security:** Sanitize markdown/links (DOMPurify), `rel="noopener noreferrer"` on external links.
