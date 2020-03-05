[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 19 Reading: Message Queues
[source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-19/DISCUSSION.html)

### Message Queues
- Queue server (QS) routes events and messaging between clients
- Any connected client can “publish” a message into the server
- Any connected client can “subscribe” to receive messages by type
- The QS is responsible for catching up a client on any subscriptions they missed while disconnected
- A message
  - package of information, by queue and event
  - queue, which bucket is it from
  - event, what what HTTP event happened
  - payload, data associated with event

### Real Time vs Queued Messaging

- Real Time: server is just the broker, if a subscriber loses connection then they miss the message
- True queues will keep tabs on the delivery(read?) status of every event/message. So then the subscriber _polls_ the server to get any messages that are _in the queue_ waiting for them to connect to the server

### Resources
- [rooms and namespaces with socket.io](https://socket.io/docs/rooms-and-namespaces/)
- [socket.io emit cheatsheet](https://socket.io/docs/emit-cheatsheet/)

