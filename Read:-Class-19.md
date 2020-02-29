## Message Queues
- runs independently and routes messages between clients
- clients can do following:
  - publish a message into the server
  - subscribe to received messages by type
- has the ability to see which clients are connected 

## Messages
- package of information categorized by queue and event
1. queue - Which general bucket does this message belong
2. event - What event has happened
3. payload - data associated with the event

## Real Time vs Queued Messaging
- real time: processed and immediately broadcasted to subscribers (lost connection = missed message)
- queued messaging: keeps track of delivery status of message and keeps messages in queue until delivery is successful

[Rooms and Namespaces](https://socket.io/docs/rooms-and-namespaces/ 'Rooms and Namespaces')
[Socket.io Emit Cheatsheet](https://socket.io/docs/emit-cheatsheet/ 'Socket.io Emit Cheatsheet')