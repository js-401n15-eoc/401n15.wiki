## Web Sockets
- communications protocol with bidirectional communication between client and server over a TCP connection
- open all the time to allow real-time data transfer
- when client triggers request, it persists and waits for client or server to terminate request

## Socket.io
- library that enables real-time and full duplex communication between client and web servers
- uses WebSocket protocol for interface
- dkvkded into 2 parts that each use WebSockets:
1. client side: library that runs inside the browser
2. server side: library for Node.js

## Connections
- TCP: connection directly to a server with a keep-alive style of comms
- SOcket.io: connect to server of HTTP (session kept alive through internal WebSocket Protocol)

## Messaging
- node events sent with emit() and received with on()
- in event driven app, entire app is in memory
- with socket.io, events are shared between disconnected participants
- typical workflow:
1. Client Applications 1, 2, 3, x … connect to a running Socket.io server
2. Clients can join the common pool of connections or coalesce into groups/subgroups, if the server has been setup in this manner
3. Client Application 1 emits an event called ‘speak’ to the server, with the data ‘Hello World’
4. Server has an on('speak', (data) => {}) which “hears” that event
5. Upon processing the event, the server may elect to
broadcast() the event itself or emit() an event of it’s own.
i.e. socket.emit('heard', data) or socket.emit('speak',data)
6. Messages can be sent to individual clients, groups, or sub-groups of clients
7. Other client applications that have connected into the server may have a listener on that event type, can then “hear” it as well…
i.e. socket.on('incoming-message', text => console.log(text)
8. Not every client will have a listener for every event.
9. The server may not have a listener for every event a client sends.