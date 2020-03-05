[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 18 Reading: Socket.io
[source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-18/DISCUSSION.html)

### Web Sockets
- Communication Protocol that allows the client and server to talk over a TCP connnection. WebSocket stays open for real-time data transfer
- Client connection to Server does not terminate after request-response, instead Client is required to terminate

### Socket.io
- Full duplex communications library between Client and Server
- WebSocket protocol provides interface
- Has in-house tools for broadcasting, namespacing, ways to group users
- Client library in browser, Server library for Node.js

### Connections
- TCP connections are `keep-alive`
- Socket.io connects over HTTP, preserves session data

### Messaging
- Node events
  - sent with `emit()`
  - received with `on()`
- Notice:
  - Not every client will have a listener for every event.
  - The server may not have a listener for every event a client sends

### Resources
- [wiki on web sockets](https://en.wikipedia.org/wiki/WebSocket)
- [socket.io/docs](https://socket.io/docs/)
