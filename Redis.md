### Redis CLI

- Provided that you have installed the [Redis CLI](https://redis.io/topics/quickstart), you can use it to publish and subscribe to message on Redis from your terminal. Here are examples of some commands:

 - Make sure redis server is running by calling `redis-server`
 - Open a new terminal and execute the `redis-cli` command
 - Then execute `SUBSCRIBE "UserEvent"`. This registers a subscriber
 - Open a new terminal and execute the `redis-cli` command
 - Then execute `PUBLISH "UserEvent" "some message"`. This publishes the message to `UserEvent` and you should see   
 the subscriber receiving this message on the other terminal