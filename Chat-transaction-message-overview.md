Chat transaction message can be sent by the client to the server, or by the server to the client. Usually the client initiates the action sending chat message to the server providing his user token and body of the message. Then, server processes the transaction message by validating the user token (if it exists in registered users array), grabs the registered username of the user and broadcasts chat message to all connected users.

There are situations when server initiates chat transaction, for example when new user is registered server will broadcast chat message informing all connected users which user has just joined the chat.

### Client-to-server scenario of client attempting to broadcast his chat message to all the users:

#### Step 1: Client sends CHAT transaction message to the server

Client has to construct and send transaction message with type "chat" and in data field he should provide userToken string and body string.

#### Step 2: Server processes CHAT transaction

Server will validate userToken provided in chat transaction message and append the body string provided with {username}: where username is the name of the user associated with provided user token.

#### Step 3: Server broadcasts CHAT message to all connected users

Server will send chat message appended with username to all connected users.