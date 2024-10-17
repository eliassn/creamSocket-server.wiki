### 1\. Setting Up the Project

#### Step 1: Initialize the Project

Create a new directory for your chat app, then navigate into it:

```bash
mkdir chat-app cd chat-app
```
Next, initialize a new Node.js project:

```bash
npm init -y
```
#### Step 2: Install Dependencies

Install the necessary packages:

```bash
npm install express mongoose dotenv creamsocket-server
```
### 2\. Create the Server

#### Step 1: Create Server Directory Structure

Create a new directory for the server:

```bash
mkdir server cd server
```
Create a new file called `server.js`:

```bash
`touch server.js`
```
#### Step 2: Create MongoDB Model

Create a `models` directory and add a model for the messages:

```bash
mkdir models touch models/Message.js
```
Add the following code to `models/Message.js`:

```javascript
// models/Message.js 
const mongoose = require('mongoose');  const messageSchema = new mongoose.Schema({     content: {         type: String,         required: true,     },     createdAt: {         type: Date,         default: Date.now,     }, });  const Message = mongoose.model('Message', messageSchema); 
 module.exports = Message;`
```
#### Step 3: Implement the Server Logic

Add the following code to `server.js`:

```javascript

// server.js 
const express = require('express'); const mongoose = require('mongoose'); const { CreamSocketServer } = require('creamsocket-server'); const Message = require('./models/Message'); require('dotenv').config();  const app = express(); const PORT = process.env.PORT || 8080;  // Middleware to parse JSON app.use(express.json());  // MongoDB connection mongoose.connect(process.env.MONGODB_URI, {     useNewUrlParser: true,     useUnifiedTopology: true, });  // Serve static files from the public directory app.use(express.static('public'));  // Create a CreamSocket server const server = new CreamSocketServer({ port: PORT, host: 'localhost' });  server.on('listening', () => {     console.log(`Server is running on port ${PORT}`); });  server.on('connection', (socket) => {     console.log('New client connected');      // Send the saved messages to the newly connected client     Message.find().sort({ createdAt: -1 }).limit(50).then((messages) => {         socket.send({ type: 'initialMessages', messages });     });      socket.on('message', (message) => {         console.log('Received message:', message);          // Save the message to the database         const newMessage = new Message({ content: message.content });         newMessage.save().then(() => {             // Broadcast the message to all connected clients             server.broadcast(message);         });     });      socket.on('disconnection', () => {         console.log('Client disconnected');     }); });  // Start the server server.start();
```
### 3\. Create the Client

#### Step 1: Create Client Directory Structure

Go back to the root of the project and create a `public` directory:

```bash

cd .. mkdir public cd public
```

#### Step 2: Create an HTML File

Create an `index.html` file:

```bash
touch index.html
```
Add the following code to `index.html`:

```html
<!DOCTYPE html> <html lang="en"> <head>     <meta charset="UTF-8">     <meta name="viewport" content="width=device-width, initial-scale=1.0">     <title>Chat App</title>     <style>         body { font-family: Arial, sans-serif; }         #messages { height: 400px; overflow-y: scroll; border: 1px solid #ccc; margin-bottom: 10px; }         .message { margin: 5px; padding: 5px; border: 1px solid #ddd; border-radius: 5px; }     </style> </head> <body>     <h1>Chat App</h1>     <div id="messages"></div>     <input type="text" id="messageInput" placeholder="Type a message..." />     <button id="sendButton">Send</button>      <script src="https://cdnjs.cloudflare.com/ajax/libs/creamsocket-client/1.0.0/creamsocket-client.min.js"></script>     <script>         const messagesDiv = document.getElementById('messages');         const messageInput = document.getElementById('messageInput');         const sendButton = document.getElementById('sendButton');          const client = new CreamSocketClient({ host: 'localhost', port: 8080 });          client.connect();          // Listen for messages from the server         client.on('message', (message) => {             displayMessage(message.content);         });          // Listen for initial messages         client.on('initialMessages', (data) => {             data.messages.forEach(msg => displayMessage(msg.content));         });          // Send a message when the button is clicked         sendButton.addEventListener('click', () => {             const messageContent = messageInput.value;             if (messageContent) {                 client.sendMessage({ content: messageContent });                 messageInput.value = ''; // Clear input field             }         });          // Function to display messages         function displayMessage(content) {             const messageDiv = document.createElement('div');             messageDiv.className = 'message';             messageDiv.textContent = content;             messagesDiv.appendChild(messageDiv);             messagesDiv.scrollTop = messagesDiv.scrollHeight; // Scroll to the bottom         }     </script> </body> </html>
```
### 4\. Create a `.env` File

In the root of your project, create a `.env` file and add your MongoDB connection string:

```bash
touch .env
```
Add the following content (replace with your actual MongoDB URI):

```plaintext
MONGODB_URI=mongodb://localhost:27017/chatapp
```
### 5\. Running the Application

#### Step 1: Start the MongoDB Server

Make sure your MongoDB server is running. If you're using a local installation, you can start it with:

```bash
mongod
```
#### Step 2: Start the Node.js Server

Navigate to the `server` directory and run the server:

```bash
cd chat-app/server node server.js
```
You should see output indicating the server is running.

### 6\. Testing the Chat Application

1.  Open your web browser and go to `http://localhost:8080`.
2.  You should see the chat interface.
3.  Open multiple tabs or windows to simulate different users connecting to the chat.
4.  Type messages and send them. They should appear in all connected clients.
