# Register transaction message overview

Register transaction is initiated by the client, it's purpose is to add new user to the chat with valid and unique username, provide the client with user token that is required for further user interaction with the chat and after successful register transaction all connected users are notified of new user joining the chat.

### Step 1: Client sends REGISTER transaction message to the server

Client should have opened the WebSocket connection to the server and decided on the username that will be registered.

### Step 2: Server responds with REGISTER transaction message to the client

Server will respond with transaction message of type REGISTER with either data object containing registered username and user token that will be later used in all client-server communication, or with error message if registration was unsuccessful.
