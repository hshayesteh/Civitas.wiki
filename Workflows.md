## Chat's messages

### Sending a message to chat
- For every group that the user has access to, a group Chat is created and saved on the users device
- In terms of a direct message, the chat is created when the user tries to send the first message
- A user sends a message
- The messages is placed at the bottom of the chat's message lane
- A request containing the chat details and the new message is sent to the Message Hub and the hub relays the message to the Chat's socket.io channel 
- Message Hub must be smart enough to publish a multicast message targeted only at the participants of the chat. Also it must excludes the participants that are not online
- Message Hub will also send a request to the factory to persist the new message
- On the client's device, when a message is published to the Chat channel, it will be added to the bottom of the Message Lane for that chat if it does not exist already

### Loading the chat messages
- When the user opens Civitas app, a query is sent to the devices storage to retrieve the message lane for all the 
chats
- Then a request is sent to the server to retrieve new messages 
- If the user happen to open the chat screen while new messages are being retrieved, a progress indicator is displayed while a request is underway
- Otherwise if new messages are found, an indicator of some sort will be displayed notifying the user of the new messages

## User registration
- User provides the necessary info including the location
- A http request is sent to the Registration Service to register user and generate confirmation code
- A http request is sent to the Registration Service to confirm user's registration

