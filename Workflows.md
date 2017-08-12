## User registration
- User provides the necessary info including the location
- An http request is sent to Factory to:
 - Register user on the Registration Service and generate confirmation code
 - Save the location on Location Service
 - Save the address on Address Service
 - Save phone numbers on Phone Number Service

- User enters the confirmation code  
- A http request is sent to the Registration Service to confirm user's registration 


## Inviting friends
- User provides the necessary info for invitation
- An http request is sent to the Registration service to send the invitation

## Adding contacts
- User provides the necessary info for the new contact
- An http request is sent to the Contact service to create the new contact

## Creating a Group
- User provides the necessary info for the new group
- This will open a new screen to allow user to add members from its contacts
- An http request is sent to the Factory:
 - Factory will call the Group service to create the Group
 - Factory will call the Chat service to create the Chat

- A Chat is created on the user's device


## Messaging

### Sending a message to chat
- For every group that the user has access to, a group Chat is created and saved on the users device when the group is created (in case of the community groups, the chat will be created automatically by the app)
- In case of a direct message, the chat is created when the user tries to send the first message
- A user sends a message
- The messages is placed at the bottom of the chat's message lane
- A request containing the chat details and the new message is sent to the Message Hub and the hub relays the message to the Chat's socket.io channel 
- Message Hub must be smart enough to publish a multicast message targeted only at the participants of the chat. Also it must excludes the participants that are not on-line
- Message Hub will also send a request to the factory to persist the new message
- On the client's device, when a message is published to the Chat channel, it will be added to the bottom of the Message Lane for that chat if it does not exist already

### Loading the chat messages
- When the user opens Civitas app, a query is sent to the devices storage to retrieve the message lane for all the 
chats
- Then a request is sent to the server to retrieve new messages 
- If the user happen to open the chat screen while new messages are being retrieved, a progress indicator is displayed while a request is under way
- Otherwise if new messages are found, an indicator of some sort will be displayed notifying the user of the new messages


## Quick Cry
- User pushes the Quick Cry button and records a voice message
- The message along with the user's location is sent captured
- An http call is made to server to notify the interested parties
- Factory will retrieve all the companies from the Location service and will 
 send a request to Quick Cry service





