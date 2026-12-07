---
name: dev-api-realtime-clients
description: Real-time client design - choosing polling, long polling, Server-Sent Events or WebSockets, reconnection with backoff, resync after gaps, backpressure and throttled rendering, normalised state for fine-grained updates, virtualised lists, workers, and staleness indicators. Use when building live dashboards, chat, notifications, trading/tracking views, collaborative features or anything that streams updates to the browser.
---

# Real-time clients

## Transport choice
| Need | Use |
|---|---|
| Updates every ≥ 30 s, simple infra | Polling (with ETag, backoff when hidden) |
| Server → client stream, text, auto-reconnect, works over HTTP/2 | **SSE** (`EventSource`) |
| Bidirectional, low latency, high frequency, binary | **WebSocket** |
| Peer-to-peer media | WebRTC |
Default to SSE unless the client must send frequent messages.

## Connection lifecycle
- [ ] Reconnect with exponential backoff + jitter, capped; reset after a stable period.
- [ ] Heartbeat/ping to detect dead connections; treat silence > N s as disconnected.
- [ ] On reconnect: **resync** — resume from last event ID/sequence number, or refetch a snapshot then apply deltas. Never assume nothing was missed.
- [ ] Sequence numbers or versions on messages; drop out-of-order/duplicate updates.
- [ ] Pause or slow down when the tab is hidden; resume and resync on `visibilitychange`.
- [ ] Authenticate the connection (cookie or short-lived ticket), re-auth on token expiry; don't put long-lived tokens in the URL.

## Backpressure and rendering
- [ ] Decouple message rate from render rate: buffer incoming updates and flush once per animation frame (or every 100-250 ms for humans).
- [ ] Conflate: keep only the latest value per entity within a flush window.
- [ ] Store data normalised (by ID) so one update re-renders one row, not the whole list.
- [ ] Virtualise long lists; keep stable keys/track-by.
- [ ] Parse/aggregate heavy streams in a Web Worker; post only the view-ready diff to the main thread.
- [ ] Set a budget (e.g. main thread < 30% busy at peak message rate) and test it with a load generator.

## UX
- [ ] Show connection state (live / reconnecting / offline) and data freshness ("updated 5 s ago").
- [ ] Mark stale data visibly when disconnected; disable actions that need live state.
- [ ] Announce important changes politely via a live region; don't announce every tick.
