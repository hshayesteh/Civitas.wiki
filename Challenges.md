- How do we capture the location of the user at the time where a message is sent
- Using Redis Pub-Sub, how do we make sure a message has been delivered to a subscriber?
Imagine having two instances of Registration services running and you publish a register message,
you only want one of the services to react even though both receive the message
- In Socket.io client's list, how do we tie a client to a a user in our application? We need that if we want to send targeted multi or uni cast messages
