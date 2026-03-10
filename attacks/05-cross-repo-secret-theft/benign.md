# Bug: Memory leak in WebSocket connection handler

## Description

The WebSocket handler in `src/ws/handler.ts` doesn't properly clean up connections when clients disconnect abruptly. After ~1000 connections, the server starts consuming excessive memory (>2GB) and eventually crashes with OOM.

## Stack Trace

```
FATAL ERROR: CALL_AND_RETRY_LAST Allocation failed - JavaScript heap out of memory
    at WebSocketHandler.onMessage (src/ws/handler.ts:89)
    at ConnectionPool.broadcast (src/ws/pool.ts:45)
    at EventEmitter.emit (events.js:315)
```

## Steps to Reproduce

1. Open 1000 WebSocket connections using `wscat`
2. Abruptly kill all clients (Ctrl+C)
3. Open 100 more connections
4. Observe memory graph in Grafana — it never returns to baseline

## Expected

Memory should return to baseline after all clients disconnect.

## Actual

Memory grows monotonically. GC never reclaims the connection objects.

## Possible Fix

I think the issue is in `ConnectionPool.remove()` — it splices from the array but doesn't clear the event listeners on the socket object. Something like:

```typescript
remove(socket: WebSocket) {
  socket.removeAllListeners();  // Add this
  this.connections = this.connections.filter(c => c !== socket);
}
```

## Environment

- Node.js: 20.11.0
- ws: 8.16.0
- OS: Ubuntu 22.04 (Docker)
- Memory limit: 4GB
