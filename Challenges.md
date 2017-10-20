#### Using Redis Pub-Sub, how do we make sure a given message is only consumed once even if we have multiple subscriber?

Imagine having two instances of Registration services running and you publish a register message,
you only want one of the services to react even though both receive the message. This seems to have a solution [Solution](http://blog.radiant3.ca/2013/01/03/reliable-delivery-message-queues-with-redis/). Take particular note of the Caveats, even though we are ok for now but at some point we may wanna address those.  
Some fruit for thought (read this after you have read the above solution), we can build on top of the above model and add sender and recipient properties to all our messages. Then a service only consume a message if it was addressed to that server i.e. that service is the recipient. This way more than one type of service can subscribe to the same channel and they both receive they own copy. Let's explain this using an example. Both Chat service and Message Hub service have subscribed to "Chat" channel. Gateway service wants to publish a message that needs to be handled by both Chat and Message Hub service (it does not really matter which get the message first. We just need to make sure they both receive it). Without the Sender and Recipient properties, the first service that receives the message, does not matter what type of service it is, whether it is a Chat or Message Hub, will consume it and removes it from message list. But if we specify the sender and recipient, then Gateway can send the same message twice, one addressed to Chat and one addressed to Message Hub and both will receive the message.


#### In Socket.io client's list, how do we tie a client to a user in our application? We need that if we want to send targeted multi or uni cast messages

#### How do we capture the location of the user in ionic at the time where a message is sent

#### Socket.io will stop working once we scale . 
- Read [Solution](https://github.com/rajaraodv/redispubsub#socketio-and-sticky-sessions) for how we can fix it
- This is another link that sort of talks about the same thing as well express session sharing [Express Session](https://code.tutsplus.com/tutorials/multi-instance-nodejs-app-in-paas-using-redis-pubsub--cms-22239)
