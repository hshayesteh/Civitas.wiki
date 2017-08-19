[https://drive.google.com/file/d/0B1AXGbHk9bEjWndzWXNseHBqbmM/view](Architecture)














# Frontend Stack

Ionic, Socket.io client, Redux (client-side persistence)



# Backend Stack

NodeJs, Socket.io, Redis (Pub-Sub)





### Notes:
- Socket.io will stop working once we scale . Read [Solution](https://github.com/rajaraodv/redispubsub#socketio-and-sticky-sessions) for how we can fix it
- This is another link that sort of talks about the same thing as well express session sharing [Express Session](https://code.tutsplus.com/tutorials/multi-instance-nodejs-app-in-paas-using-redis-pubsub--cms-22239)

