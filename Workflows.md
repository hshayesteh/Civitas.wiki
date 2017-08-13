## User registration
- User provides the necessary info including the location
- An http request is sent to Factory.
- Factory publishes a message for User Service to create the user
- Once the user has been created, factory publishes the following messages at the concurrently: 
  - A message to Registration Service to register the user and generate confirmation code
  - A message to Location Service to save the location
  - A message to Address Service to save the address
  - A message to Phone Number Service to save the phone number
- Once the confirmation code is generated, Factory returns the response to the user (there is no need to wait for the other messages to complete)
- User enters the confirmation code  
- A http request is sent to Factory
- Factory publishes a message for Registration Service to confirm user's registration 
- Once the user registration is confirmed, Factory returns the response to the user


## Inviting friends
- User provides the necessary info for invitation
- An http request is sent to Factory.
- Factory publishes a message for Registration Service to send the invitation
- Once invitation is sent, Factory returns the response to the user

## Adding contacts
- User provides the necessary info for the new contact
- An http request is sent to Factory.
- Factory publishes a message for Contact service to create the new contact
- Once contact is created, Factory returns the response to the user

## Creating a Group
- User provides the necessary info for the new group
- This will open a new screen to allow user to add members from its contacts
- An http request is sent to the Factory.
- Factory publishes a message for Group service to create the Group
- Factory publishes a message for Chat service to create the Chat
- Once Group and Chat are created, Factory returns the response to the user
- A Chat is created on the user's device

## Messaging

### Sending a message to chat
- For every group that the user has access to, a group Chat is created and saved on the users device when the group is created (in case of the community groups, the chat will be created automatically by the app)
- In case of a direct message, the chat is created when the user tries to send the first message
- A user sends a message
- The messages is placed at the bottom of the chat's message lane
- An http request containing the chat details and the new message is sent to the Factory.
- Factory publishes a message for Message Hub service to relays the message to the Chat's socket.io channel 
 Message Hub must be smart enough to publish a multicast message targeted only at the participants of the chat.    
 Also it must excludes the participants that are not on-line
- At the same time Factory publishes a message for Message service to persist the message
- On the client's device, when a message is published to the Chat channel, it will be added to the bottom of the Message Lane for that chat if it does not exist already
- At alter stage we can sent stage update messages back to the user's device to see if the messages was delivered or read or ...

### Loading the chat messages
- When the user opens Civitas app, a query is sent to the devices storage to retrieve the message lane for all the chats

- An http request is sent to the Factory.
- Factory publishes a message for Chat service to retrieve new messages 
- Once messages are retrieved, Factory returns the response to the user
- If the user happen to open the chat screen while new messages are being retrieved, a progress indicator is displayed while a request is under way
- Otherwise if new messages are found, an indicator of some sort will be displayed notifying the user of the new messages


## Quick Cry
- User pushes the Quick Cry button and records a voice message
- The message along with the user's location is captured
- An http call is made to server to notify the interested parties
- An http request is sent to the Factory.
- Factory publishes a message for Location service to retrieve all AR the companies near user's location
- Once the companies are retrieved, Factory publishes a message for Quick Cry service to notify the interested parties
- Once AR companies are notified, Factory returns the response to the user




