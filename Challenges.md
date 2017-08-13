- How do we capture the location of the user at the time where a message is sent

- Using Redis Pub-Sub, how do we make sure a given message is only consumed once even if we have multiple subscriber?
Imagine having two instances of Registration services running and you publish a register message,
you only want one of the services to react even though both receive the message. This seems to have a solution [Solution](http://blog.radiant3.ca/2013/01/03/reliable-delivery-message-queues-with-redis/). Take particular note of the Caveats, even though we are ok for now but at some point we may wanna address those

- In Socket.io client's list, how do we tie a client to a a user in our application? We need that if we want to send targeted multi or uni cast messages
