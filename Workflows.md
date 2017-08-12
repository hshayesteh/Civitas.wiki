## Group's messages

### Sending a message
- For every group that the user has access to, a Chat is created and saved on the users device
- A user sends a message to the group
- The messages is placed at the bottom of the chat's message lane
- A request containing the chat details and the new message is sent to the Message Hub and the hub relays the message to the Chat's socket.io channel 
- Message Hub must be smart enough to publish a multicast message targeted only at the participants of the chat
- Message Hub will also send a request to the factory to persist the new message
- On the client's device, when a message is published to the Chat channel, it will be added to the bottom of the Message Lane for that chat if it does not exist already

### Loading the Group messages
- When the user opens Group's chat screen, a query is sent to the devices storage to retrieve the message lane for the 
chat
- Then a progress indicator is displayed while a request is sent to the server to retrieve new messages 

