# Socket.IO Valkey Adapter

> A native [Valkey](https://valkey.io) adapter for [Socket.IO](https://socket.io) — enabling real-time, multi-server WebSocket broadcasting backed by Valkey Pub/Sub.

**Team:** Stalwart Team · **Hackathon:** Valkey Hackathon 2026 (Track A — Integration #27)

Repository: https://github.com/chandu-s-1729/socket-valkey-adaptor_stalwart-team

---

## Problem

A single Socket.IO server keeps all connected clients in memory, so broadcasting to a room is trivial. But once you scale **horizontally** across multiple Node.js processes or machines behind a load balancer, each server only knows about *its own* clients:

- Client **A** connects to **Server 1**
- Client **B** connects to **Server 2**
- Both are in room `chat-42`
- A message emitted on Server 1 never reaches Client B, because Server 1 has no knowledge of Server 2's sockets.

An **adapter** solves this by coordinating all server instances through a shared message bus.

## Solution

This package implements the Socket.IO `Adapter` interface using **Valkey Pub/Sub** as the message bus:

1. Every Socket.IO server instance connects to the same Valkey server.
2. When a server broadcasts, it **publishes** the message (with target rooms / excluded sockets metadata) to a Valkey channel.
3. Every server **subscribes** to that channel and receives the message.
4. Each receiving server delivers the message to its **own local clients** that match the target rooms.

For cluster-wide operations (e.g. `fetchSockets()`, `socketsJoin()`, remote disconnects), the adapter uses a **request/response pattern over Pub/Sub** — one server publishes a request with a unique ID, all servers reply, and the requester aggregates responses until everyone answers or a timeout is reached.

Valkey is only the courier between servers — actual client delivery always happens locally on each server.

## Why Valkey

- **Drop-in Redis compatibility** — Valkey is a community-driven, Linux Foundation-backed open-source fork of Redis 7.2, so the proven Pub/Sub broadcast model carries over directly.
- **Open source forever** — BSD licensed, no licensing risk.
- Built on the official **[Valkey GLIDE](https://github.com/valkey-io/valkey-glide)** client for first-party connection handling, Pub/Sub, and cluster support.

## Architecture

```
        ┌───────────┐     publish      ┌──────────┐     deliver to
Client A│ Server 1  │ ───────────────▶ │          │ ──────────────▶ local clients
────────│ (Node.js) │ ◀─────────────── │  Valkey  │
        └───────────┘     subscribe    │ Pub/Sub  │
        ┌───────────┐                   │          │
Client B│ Server 2  │ ◀───────────────▶ │          │ ──────────────▶ local clients
────────│ (Node.js) │                   └──────────┘
        └───────────┘
```

## Features

- [ ] Cross-server room broadcasting via Valkey Pub/Sub
- [ ] Targeted emits (specific rooms, multiple rooms, with exclusions)
- [ ] Cluster-wide room membership tracking
- [ ] `fetchSockets()` across all server instances
- [ ] `socketsJoin()` / `socketsLeave()` for remote sockets
- [ ] Remote socket disconnect
- [ ] Built on Valkey GLIDE client
- [ ] CI tests proving multi-instance message flow

## Installation

```bash
npm install @stalwart-team/socket-valkey-adapter
```

> Note: package name TBD — update once published to npm.

## Usage

```js
const { Server } = require("socket.io");
const { createAdapter } = require("@stalwart-team/socket-valkey-adapter");
const { GlideClient } = require("@valkey/valkey-glide");

const pubClient = await GlideClient.createClient({
  addresses: [{ host: "localhost", port: 6379 }],
});
const subClient = await GlideClient.createClient({
  addresses: [{ host: "localhost", port: 6379 }],
});

const io = new Server({
  adapter: createAdapter(pubClient, subClient),
});

io.listen(3000);
```

## Verifying It Works

The whole point is doing what a single server *cannot*:

1. Start **2+ Socket.IO server instances** pointed at one Valkey.
2. Connect one client to each instance and put them in the same room.
3. Emit from one server — confirm the client on the *other* server receives it.
4. Test cluster-wide ops: room counts, `fetchSockets()`, forcing a remote socket to leave a room.

## References

- [Socket.IO Redis Adapter](https://github.com/socketio/socket.io-redis-adapter) — reference Pub/Sub design
- [Socket.IO Adapter (base interface)](https://github.com/socketio/socket.io-adapter) — the contract this package implements
- [Socket.IO Redis Streams Adapter](https://github.com/socketio/socket.io-redis-streams-adapter) — alternative Streams-based approach
- [Valkey GLIDE Client](https://github.com/valkey-io/valkey-glide)
- [Valkey](https://valkey.io)

## License

BSD-3-Clause

---

Built for the **Valkey Hackathon 2026** · Amazon HYD13, Hyderabad