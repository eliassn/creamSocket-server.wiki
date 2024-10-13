## **GitHub Wiki Documentation**

### **1\. CreamSocket-Server Documentation**

# CreamSocket-Server

**CreamSocket-Server** is a custom WebSocket server implementation built from scratch using Node.js. It provides robust functionalities for managing WebSocket connections, sending messages, broadcasting notifications, and handling various WebSocket events.

## Table of Contents

1.  [Overview](#overview)
2.  [Installation](#installation)
3.  [Getting Started](#getting-started)
4.  [API Reference](#api-reference)
    -   [Constructor](#constructor)
    -   [Methods](#methods)
    -   [Events](#events)
5.  [Examples](#examples)
    -   [Basic Server Setup](#basic-server-setup)
    -   [Handling Notifications](#handling-notifications)
6.  [Advanced Features](#advanced-features)
    -   [Broadcasting Notifications](#broadcasting-notifications)
7.  [Troubleshooting](#troubleshooting)
    -   [Common Issues](#common-issues)
8.  [Contributing](#contributing)
9.  [License](#license)

## Overview

**CreamSocket-Server** facilitates the creation and management of WebSocket servers without relying on third-party libraries like ws or socket.io. It leverages Node.js's built-in net and events modules to handle TCP connections and event-driven architecture, respectively.

### Key Features

-   **Event-Driven Architecture**: Seamlessly handle events such as client connections, messages, notifications, and disconnections.
-   **Custom Notifications**: Send and receive custom notification frames to enhance real-time communication.
-   **Broadcasting**: Efficiently broadcast messages and notifications to all connected clients.
-   **TypeScript Support**: Comes with comprehensive TypeScript declaration files (.d.ts) for type safety and IntelliSense support.

## Installation

To use **CreamSocket-Server** in your project, follow these steps:

1.  bash Copier le code npm install creamsocket-server
2.  Copier le code 
```javascript
import { CreamSocketServer } from 'creamsocket-server';
```

## Getting Started

Here's a quick guide to set up and run a CreamSocketServer.

### 1\. Import the Server Class



Copier le code
```javascript 
import { CreamSocketServer } from 'creamsocket-server';
```

### 2\. Initialize the Server

Copier le code
```javascript
const server = new CreamSocketServer({ port: 8080, host: 'localhost' });`
```
### 3\. Set Up Event Listeners

Copier le code
```javascript
server.on('listening', () => {    console.log('Server is listening on localhost:8080');  });  server.on('connection', (socket) => {    console.log('New client connected.');    socket.on('message', (msg) => {      console.log('Received message from client:', msg);      // Echo the message back to the client      server.sendMessage(socket, `Server echo: ${msg}`);    });    socket.on('notification', (notification) => {      console.log('Received notification from client:', notification);      // Optionally, broadcast the notification to all clients      server.broadcastNotification(`Broadcast: ${notification}`);    });  });``
```
### 4\. Start the Server

Copier le code
```javascript
server.start();`
```
## API Reference

### Constructor

#### new CreamSocketServer(options: CreamSocketServerOptions)

Creates a new instance of the CreamSocketServer.

-   **Parameters:**
    -   options (CreamSocketServerOptions): Configuration options for the server.
-   **CreamSocketServerOptions:**
    -   port (number): The port number the server listens on.
    -   host (string, optional): The host address the server binds to. Defaults to 'localhost'.
**Example:**

Copier le code
```javascript
const server = new CreamSocketServer({ port: 8080, host: 'localhost' });
```
### Methods

#### start(): void

Starts the WebSocket server, making it listen for incoming connections.

**Example:**

Copier le code
```javascript
server.start();
```
#### stop(): void

Stops the WebSocket server, closing all active connections.

**Example:**

Copier le code
```javascript
server.stop();
```

#### sendMessage(socket: Socket, message: string): void

Sends a text message to a specific client.

-   **Parameters:**
    -   socket (Socket): The target client's socket.
    -   message (string): The message to send.
**Example:**

Copier le code
```javascript
server.sendMessage(clientSocket, 'Hello, Client!');
```

#### sendNotification(socket: Socket, notification: string): void

Sends a notification to a specific client.

-   **Parameters:**
    -   socket (Socket): The target client's socket.
    -   notification (string): The notification to send.
**Example:**

Copier le code
```javascript
server.sendNotification(clientSocket, 'You have a new alert!');`
```
#### broadcast(message: string): void

Broadcasts a text message to all connected clients.

-   **Parameters:**
    -   message (string): The message to broadcast.
**Example:**

Copier le code
```javascript
server.broadcast('Server will undergo maintenance at midnight.');`
```
#### broadcastNotification(notification: string): void

Broadcasts a notification to all connected clients.

-   **Parameters:**
    -   notification (string): The notification to broadcast.
**Example:**
Copier le code
```javascript
server.broadcastNotification('New version available!');
```
### Events

#### 'listening'

Emitted when the server starts listening for connections.

**Listener Signature:**
Copier le code
```javascript
() => void
```
**Example:**

Copier le code
```javascript
server.on('listening', () => {    console.log('Server is now listening for connections.');  });`
```
#### 'connection'

Emitted when a new client connects to the server.

-   **Parameters:**
    -   socket (Socket): The connected client's socket.
**Listener Signature:**

Copier le code
```javascript
(socket: Socket) => void`
```
**Example:**
Copier le code
```javascript
server.on('connection', (socket) => {    console.log('A new client has connected.');  });
```
#### 'message'

Emitted when a message is received from a client.

-   **Parameters:**
    -   socket (Socket): The client's socket.
    -   message (string): The received message.
**Listener Signature:**

Copier le code
```javascript
(socket: Socket, message: string) => void
```
**Example:**
Copier le code
```javascript
server.on('message', (socket, message) => {    console.log(`Message from client: ${message}`);  });
```
#### 'notification'

Emitted when a notification is received from a client.

-   **Parameters:**
    -   socket (Socket): The client's socket.
    -   notification (string): The received notification.
**Listener Signature:**

Copier le code
```javascript
(socket: Socket, notification: string) => void
```
**Example:**

Copier le code
```javascript
server.on('notification', (socket, notification) => {    console.log(`Notification from client: ${notification}`);  });
```
#### 'disconnection'

Emitted when a client disconnects from the server.

-   **Parameters:**
    -   socket (Socket): The disconnected client's socket.
**Listener Signature:**

Copier le code
```javascript
(socket: Socket) => void
```

**Example:**
Copier le code
```javascript
server.on('disconnection', (socket) => {    console.log('A client has disconnected.');  });
```

#### 'close'

Emitted when the server is closed.

**Listener Signature:**

Copier le code
```javascript
() => void
```

**Example:**

Copier le code
```javascript
server.on('close', () => {    console.log('Server has been shut down.');  });
```

## Examples

### Basic Server Setup

Copier le code
```javascript
// server.js  import { CreamSocketServer } from 'creamsocket-server';  const server = new CreamSocketServer({ port: 8080, host: 'localhost' });  server.on('listening', () => {    console.log('Server is listening on localhost:8080');  });  server.on('connection', (socket) => {    console.log('New client connected.');    socket.on('message', (msg) => {      console.log('Received message from client:', msg);      // Echo the message back to the client      server.sendMessage(socket, `Server echo: ${msg}`);    });    socket.on('notification', (notification) => {      console.log('Received notification from client:', notification);      // Optionally, broadcast the notification to all clients      server.broadcastNotification(`Broadcast: ${notification}`);    });  });  server.start();
```
**Running the Server:**

Copier le code
```javascript
node server.js
```

### Handling Notifications

Notifications allow clients to send important alerts or updates without using standard message frames. Here's how to handle notifications on the server side.

Copier le code
```javascript
// server.js  import { CreamSocketServer } from 'creamsocket-server';  const server = new CreamSocketServer({ port: 8080 });  server.on('listening', () => {    console.log('Server is listening on port 8080');  });  server.on('connection', (socket) => {    console.log('Client connected.');    socket.on('notification', (notification) => {      console.log('Received notification:', notification);      // Handle the notification (e.g., log it, trigger an action)      // Optionally, respond with a notification      server.sendNotification(socket, 'Notification received.');    });    // Send a notification to the client    server.sendNotification(socket, 'Welcome to CreamSocketServer!');  });  server.start();
```

**Client Sending a Notification:**
Copier le code
```javascript
// client.js  import { CreamSocketClient } from 'creamsocket-client';  const client = new CreamSocketClient({    host: 'localhost',    port: 8080,    path: '/',  });  client.on('open', () => {    console.log('Connected to server.');    // Send a notification to the server    client.sendNotification('Client has joined the chat.');  });  client.on('notification', (notification) => {    console.log('Received notification from server:', notification);  });  client.connect();
```

## Advanced Features

### Broadcasting Notifications

**CreamSocket-Server** allows broadcasting notifications to all connected clients, enabling real-time updates across multiple clients.

**Server-Side Implementation:**

Copier le code
```javascript
// server.js  import { CreamSocketServer } from 'creamsocket-server';  const server = new CreamSocketServer({ port: 8080 });  server.on('listening', () => {    console.log('Server is listening on port 8080');  });  server.on('connection', (socket) => {    console.log('Client connected.');    // Listen for notifications from clients    socket.on('notification', (notification) => {      console.log('Received notification:', notification);      // Broadcast the notification to all clients      server.broadcastNotification(`Broadcast: ${notification}`);    });  });  server.start();
```

**Client-Side Implementation:**

Copier le code
```javascript
// client.js  import { CreamSocketClient } from 'creamsocket-client';  const client = new CreamSocketClient({    host: 'localhost',    port: 8080,    path: '/',  });  client.on('open', () => {    console.log('Connected to server.');    // Send a notification to the server    client.sendNotification('Client has joined the chat.');  });  client.on('notification', (notification) => {    console.log('Received notification from server:', notification);  });  client.connect();
```

**Expected Output:**

-   Copier le code
```javascript
Server is listening on port 8080Client connected.Received notification: Client has joined the chat.
```
-   Copier le code
```javascript
Connected to server.Received notification from server: Broadcast: Client has joined the chat.
```
## Troubleshooting

### Common Issues

#### 1\. **Cannot Find Module 'events'**

**Issue:** When compiling or running TypeScript projects using CreamSocketServer or CreamSocketClient, you might encounter an error: Cannot find module 'events'.

**Solution:**

-   Copier le code
```bash
npm install --save-dev @types/node
-   Ensure your tsconfig.json includes the Node.js type definitions.jsonCopier le code{ "compilerOptions": { "target": "ES6", "module": "ESNext", "strict": true, "esModuleInterop": true, "skipLibCheck": true, "forceConsistentCasingInFileNames": true, "types": \["node"\] }, "include": \["src/\*\*/\*"\], "exclude": \["node\_modules"\]}
```
#### 2\. **'this' is Undefined in Event Callbacks**

**Issue:** Encountering errors where this is undefined within event callbacks when using CreamSocketClient.

**Solution:**

-   Arrow functions inherit the this context from their enclosing scope.javascriptCopier le codethis.socket.on('data', (data) => this.\_handleData(data));
-   Alternatively, bind the method to the class instance.javascriptCopier le codethis.socket.on('data', this.\_handleData.bind(this));

#### 3\. **TypeScript Declaration Mismatch**

**Issue:** TypeScript reports mismatches between the implementation and the declaration files.

**Solution:**

-   Verify that all methods and events declared in .d.ts files are implemented in .js files with matching signatures.
-   If you manually edited .d.ts files, consider automating the generation using TypeScript to prevent inconsistencies.

#### 4\. **Notifications Not Being Received**

**Issue:** Notifications sent from the server or client are not being received by the intended recipients.

**Solution:**

-   Both server and client should agree on the opcodes used for different frame types (e.g., 0x2 for notifications).
-   Confirm that event listeners for 'notification' are correctly set up on both ends.javascriptCopier le code
```javascript
server.on('notification', (socket, notification) => { /\* ... \*/ });// Clientclient.on('notification', (notification) => { /\* ... \*/ });
```
-   Add console logs within \_encodeFrame and \_decodeFrame methods to verify that frames are correctly processed.

## Contributing

Contributions are welcome! To contribute to **CreamSocket-Server**, please follow these guidelines:

1.  Click the "Fork" button at the top-right corner of the repository page to create your own copy.
2.  bashCopier le codegit clone https://github.com/yourusername/cream-socket-server.gitcd cream-socket-server
3.  bashCopier le codegit checkout -b feature/your-feature-name
4.  bashCopier le codegit commit -m "Add your descriptive commit message"
5.  bashCopier le codegit push origin feature/your-feature-name
6.  Navigate to the original repository and click on "Compare & pull request" to submit your changes for review.

## License

This project is licensed under the MIT License.
