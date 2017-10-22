### Registration View
- User is prompted to enter user details along with the cell number
- User will be navigated to the next screen where it can enter the confirmation
code or request for resend
- Once confirmed, user will be navigated to Inbox view

### Inbox View
- A call is made to the server to get all `chat-participants` where user matches the current user


### Group Chat View
- User clicks on a group message item and in the inbox and will be navigated to the chat view
- All the messages that have been cached on user phones for that chat will be displayed
- A call is made in the background to the server to get new messages
- If there are any new messages the user will be notified (not decided how)
- Each message has a `from` property which is the user who sent the message


### Friend Chat View
- User clicks on a friend message item and in the inbox and will be navigated to the chat view
- The rest is more or less same as above


### Mute a Chat
- In the chat view, user clicks on the chat mute menu item
- A service call is made to the backend to update chat status to mute


### Draft view
- In inbox view, user clicks on the draft FAB button
- The draft view will display a list of friends

### Creating a friend chat
- In draft view, If a single friend is clicked, user will be navigatged to an
empty Friend Chat room View where it can initiate a chat with a friend
- Once the user clicks on the send button, the following should happen on the backend:
  - A [chat](https://github.com/dambileh/Civitas/wiki/Models#chat) entity needs to be created
  - A [chat-participant](https://github.com/dambileh/Civitas/wiki/Models#chat-participant) entity needs to be created for all of the participants including the chat owner
  - The sending user should get a response containing its chat-participant entity

### Creating a group chat
- In Draft view, if multiple friends are selected using long press, then a confrim FAB button is displayed
- Once the user clicks on the FAB button, it will be navigated to Group Create view

### Group Create view
- Will have ui components to allow:
 - Adding a name
 - Adding a description
 - Adding an avatar
- Once the user clicks on the create button, the following should happen on the backend
  - A [chat](https://github.com/dambileh/Civitas/wiki/Models#chat) entity needs to be created
  - A [chat-participant](https://github.com/dambileh/Civitas/wiki/Models#chat-participant) entity needs to be created for all of the participants including the chat owner
  - A socket.io signal needs to be sent to inbox of all the participants of the group informing them
    about the creation of the group (is it really necessary? Since they will know about it
    once the first message is sent to the chat)
  - The sending user should get a response containing its chat-participant entity

### Sending a message
- In chat room, user types the message and hit send
- Depending on the type of chat (friend or group) a payload is built
up and sent to the server (chat/{id}/message)

- The server updates the message status to 'sent'
- The server updates the chat record by adding the message to the lane
      (WIP how to handle different types of messages)
- Then server checks if there is a chat-participant record for all the chat.participant users,
 otherwise a new one created. Then that record is forwarded to the
 the participants (no need to send to the sender user again) using a socket.io
 message (make sure the chat-participant record is populated)
- NOTE: Consider performing the persistence of the messages and message relay (socket.io)
 in two different service like Message Hub and Chat service and possibly in parallal to
 speed up the message relay process. I think there is no reason for the server
 to wait for the Chat entity to get updated before relaying the message to the
 participants. These two operations could happen in parallel. Of course there is a possibility that the  persistence of the message fails. We need to think of something to cater for that scenario, but in my opinion the gained performance in parallel execution outweighs that risk.

### Sending status update message
- When the user devcice receives a socket.io message for a friend chat, it should
  send status update message back to the server on following actions:
   - When the message is received
   - When the message is read by the user
- Then server needs to relay the update back to the participants

### Receiving a message
- We should be able to handle  message receive in diiferent scenarios
  - app is in background,
  - app is in focus but in a different screen
  - app is in focus and is in the same chat-room
  - the chat is muted
 
### How a user joins a community chat group
- This should automatically happen on confirmation of the registration

### Group info view
- In the chat room, user clicks on the group info menu item
- the name, description, owner and members of the group are displayed
- User can update the group details as well as the participants

### Updating a group chat info and participants


### Leaving a group chat
- this can be accomplished by removing the chat-participant record for the
user
- the user needs to be removed from the chat.participants list as well

### Deleting a friend chat
- this can be accomplished by removing the chat-participant record for the
user
- the user needs to be removed from the chat.participants list as well
- If there is no other chat-participant record that is referencing the chat,
then the chat record should be removed as well

### Deleting a group chat by admin

- Deleting a group chat should delete the chat record along with all the chat-participants

### Deleting a message