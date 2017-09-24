### [Asset Repository Service]
- Handles operations related to `Asset` entity 
- Look at storing the assets on Amazon S3 and only saving the Ids in Mongo

**Actions**: CRD
- Assets belong to community
- Assets have different types: image, video, audio

**Model**

```
{
    "type": (enum["image" , "video", "audio"]),
    "addressId" (_id),
    "ownerType", (enum["community"]),
    "ownerId" (_id)
}
```



### [Chat  Service]
- Handles operations related to `Chat` and `Message` entities 

#### [Chat]
**Actions**: CRUD

**Model**
#### [Chat]
```
{
    "admin": {
        kind: (enum["user", "community"]),
        item: (_id) the id of the admin who owns this chat
    },
    "participant" : {
       kind: (enum["group", "friend"]),
       item: (_id) the id of the participant that will receive the message
    },
    "messageLane" ([_id]) This is a stack where the new messages are added on top. We need to have some sort of
                      data retention policy for the messages
}

```

#### [Chat participant]

```
{
   "status" : (enum["mute", "unmute"]),
   "participant": {
       kind: (enum["user"]),
       item: (_id)  the id of the participant
    } ,
   "chat": (_id) the id of the chat
}
```

#### [Message]

**Actions**: CRUD
- Messages have 2 types of owners: User and Group
- only string\text content is save in the DB, the media is discarded

**Model**
```
{
   "content" (string, media),
   "content-type" (enum["text", "media"]),
   "sender": {
       kind: (enum["user", "community"]),
       item: (_id), (The senders id )
    }
   "status" (enum["delivered", "sent", "read", "acknowledged", "created", "failed"])
}
```

**Statuses**

```acknowledged```: Means the the Message Hub has received the message

```sent```: Means that the message has been published by the hub

```delivered```: Means that the message has reached the client's device

```read```: Means that message was read by the client

```failed```: Means that the message hub was unable to send the message

### [Contact Service]

- Handles operations related to `Address` and `Phone number` entities 

#### [Address]

**Actions**: CRUD

**Address Model**

```
{
   "ownerType", (enum["company", "person", "user"]),
   "ownerId" (_id)
   "line1" (string),
   "line2" (string),
   "city" (string),
   "province" (string),(optional)
   "state" (string),(optional),
   "country" (string),
   "postalCode" (string),
   "location" (location)
} 
```

**Location Model**

```
{
    "type": "Point",
    "coordinates": [-73.856077, 40.848447]
}
```

#### [Phone Number]

**Actions**: CRUD

**Model**

```
{
   "number" (string),
   "type" (enum["personal", "business", "home"]),
   "ownerType", (enum["company", "person", "user"]),
   "ownerId" (_id)
} 
```


### [Community]
- Handles operations related to `Community` entity

**Actions**: CRUD
- Communities can have groups
- Communities have companies

**Model**

```
{
   "name" (string),
   "addressId" (_id),
   "groups"  ([_id]),
   "companies" ([_id])
} 
```


### [Company]
- Handles operations related to `Company` entity

- Companies have branches. The branch and the name should be unique
- Companies can be created by representative (AR companies) or system generated
(Police department)

**Model**

```
{
   "name" (string),
   "branch" (string),
   "type" (enum["rep", "sys"]),
   "representative" : ([_id]), ids of persons,
   "addresses" : ([_id]) ,
   "phoneNumbers" : ([_id])
} 
```


### [Gateway\Factory]

- All the application routes are exposed here
- Performs Authentication and Authorization
- Based on user permission, will call the factory to perform 
route actions


### [Group]
- Handles operations related to `Group` entity

**Actions**: CRUD
- We have 2 types of groups, user and community 
- Groups have members

**Model**

```
{
   "name" (string),
   "avatarId" (_id), this is not an asset, rather the id of the image that we save
                       on the users device database,
   "description" (string),
   "type" (enum["user", "community"]),
   "ownerId" (_id), the id of either user or community that created the group
   "members" ([_id]) the id of the users that are member
} 
```



### [Message Hub]

- It uses the socket.io as well of as Redis Pub-sub to handle message relay and distribution
- Is called by Gateway to direct messages to the clients


### [Nginx]

- Our web server


### [Person]
- Handles operations related to `Person` entity

**Actions**: CRUD
- Persons are just random individuals that are used for different purposes

**Model**

```
{
   "name" (string),
   "addresses" : ([_id]),
   "phoneNumbers" : ([_id])
} 
```


### [Quick Cry]
- notify: Will send messages to the interested parties (User's AR company and other AR companies in the vicinity)
through the Message Hub


### [Registration]

- Registers users:
 - Uses [speakeasy](https://github.com/speakeasyjs/speakeasy) to generate confirmation code
 and uses [twilio](https://www.twilio.com) to SMS the code to the user's device
 - This is also another node library that uses twilio [node-twilio-verify](https://github.com/bcfchen/node-twilio-verify)

- Confirms registration:
 -The confirmation code is verified against the database and if successful, the user will be activated

- Sends invitations
 - Sends an invitation SMS to the provided number

**Model**

```
{
   "userId" (_id),
   "code" (string)
} 
```

### [User]
- Handles operations related to `User` entity

**Actions**: CRUD

**Model**

```
{
   "firstName" (string),
   "lastName" (string),
   "email" (string),
   "status" (enum["active", "inactive"]),
   "addressId" (_id),
   "arCompanies" : ([_id]), optional - The _id of the companies 
   "phoneNumber" : (_id)
   "images" : ([_id]), this is not an asset, rather the id of the image that we save
                       on the users device database,
   "avatarId" : (_id) out of above images one will be used as avatar,
   "friends" : the user ids of the user's friends
} 
```
