## Group's messages

### Sending a message
- For every group that the user has access to, a Message Lane (Q) is created and saved on the users device
- A user sends a message to the group
- The messages is placed at the bottom of the Message Lane
- A copy of the message is sent to the Message Hub and the hub relays the message to the Group's socket.io channel 
- Message Hub must be smart enough to publish a multicast message targeted only at the members of that group
- On the client's device, when a message is published to the Group channel, it will be added to the bottom of the Message Lane for that group

chat

{

}

