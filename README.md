# Real-time Collaborative Whiteboard

## Goal

Build a multi-user collaborative whiteboard where multiple clients can draw on the same board in real time, see each other’s presence and cursors, and have the board state persist across disconnects and server restarts.

This project exists to force competence in concurrent systems, WebSocket lifecycle management, shared state, and durable storage under real usage. It is not a product demo for its own sake.

## MVP Scope (First Version)

The first version is complete when all of the following work reliably:

- A user can create a board or join an existing board via a short code or link
- Multiple clients can connect to the same board simultaneously
- Freehand drawing strokes appear on all connected clients with low latency
- Live presence: who is currently on the board
- Live cursors (position updates)
- When a client disconnects and reconnects, it receives the current board state
- Board state is stored in Postgres and survives server restart
- Basic authentication (JWT or session-based)
- The entire system runs in Docker
- The system is deployed to a public URL that other people can open and use

Nothing beyond this list belongs in the first version.

## Technical Requirements

### Backend (Go)

- Single binary service
- WebSocket endpoint for real-time communication
- HTTP endpoints for board creation, joining, and initial state loading
- Concurrent handling of multiple connections per board
- Clean separation between the real-time layer and the persistence layer
- Graceful handling of client disconnects and reconnections
- Basic authentication

### Data

- Postgres for durable board state (strokes / objects) and board metadata
- In-memory representation of active boards and connected clients is acceptable for the real-time layer, as long as the durable state is correct

### Deployment

- Multi-stage Docker build
- Can be started with a single command (docker compose is fine)
- Publicly reachable

### Frontend

- Minimal working canvas
- WebSocket client that can send strokes, cursor positions, and presence
- Enough UI to create/join a board and see other users
- No design polish required

## Explicitly Out of Scope (First Version)

- Microservices
- Message queues / Redis / NATS / Kafka
- Kubernetes
- Advanced CRDTs or operational transformation
- Perfect conflict-free concurrent editing theory
- Beautiful UI / animations / mobile responsiveness
- User accounts beyond basic auth
- Board permissions / sharing controls beyond a simple join code
- Recording / playback of sessions
- File uploads or image support

These can be considered only after the MVP is stable and deployed.

## Success Criteria

The project is considered successful for learning purposes when:

1. Two or more browsers can draw on the same board and see each other’s strokes in real time.
2. Presence and cursors update correctly.
3. A client can disconnect, reconnect, and recover the current board state.
4. The server can be restarted and the board is still intact.
5. The system is running on a public URL.
6. You can explain the main concurrency and networking failure modes you encountered and how you handled them.

## Constraints

- Use Go for the backend.
- Pick one WebSocket library and stay with it (nhooyr/websocket or gorilla/websocket).
- Prefer simple and correct over clever architecture.
- Do not introduce new infrastructure until the current version is stable.
- Limit LLM usage: use it only to understand a concept, then implement yourself. If you cannot implement it without repeated help, you do not understand it yet.

## Suggested Starting Order

1. Basic HTTP server + WebSocket upgrade that can accept multiple connections and broadcast a simple message.
2. Board concept (create / join) and connection grouping by board.
3. Stroke messages (send + broadcast).
4. Presence and cursor messages.
5. Postgres schema and persistence of strokes.
6. Reconnection + state recovery.
7. Basic auth.
8. Dockerize and deploy.

Do not jump ahead. Each step should work before the next is started.

## Notes

This project will surface real problems: race conditions, partial message delivery assumptions, reconnection storms, state divergence, and Postgres contention under concurrent writes. Those problems are the curriculum. Solving them carefully is more valuable than adding features.
