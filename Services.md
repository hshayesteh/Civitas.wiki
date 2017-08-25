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
    "address-id" (_id),
    "owner-type", (enum["community"]),
    "owner-id" (_id)
}
```



### [Chat  Service]
- Handles operations related to `Chat` and `Message` entites 

#### [Chat]
**Actions**: CRUD

**Model**

```
{
   "type" : (enum["direct", "group"]),
   "status" : (enum["mute", "unmute"]),
   "owner-id" (_id) it will either a user or a group id
   "message-lane" ([_id]) This is a stack where the new messages are added on top. We need to have some sort of 
                      data retention policy for the messages,
   "participants" ([_id]) the id of the users that participate in the chat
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
   "from" (_id), (this can be a user or group),
   "to" (this can be a user or group),
   "type" (enum["unicast", "broadcast"]),
   "status" (enum["delivered", "sent", "read", "acknowledged", "created"]),
} 
```

**Statuses**

```created``` : The initial status of the message meaning that it has departed the client's device

```acknowledged```: Means the the Message Hub has received the message

```sent```: Means that the message has been published by the hub

```delivered```: Means that the message has reached the client's device

```read```: Means that message was read by the client



### [Contact Service]

- Handles operations related to `Address` and `Location` and `Phone number` entites 

#### [Address]

**Actions**: CRUD

**Model**

```
{
   "owner-type", (enum["company", "person", "user"]),
   "owner-id" (_id)
   "line 1" (string),
   "line 2" (string),
   "city" (string),
   "province" (string),(optional)
   "state" (string),(optional),
   "country" (string),
   "postal-code" (string)
} 
```


#### [Location]

**Actions**: CRUD

**Model**

```
{
    "type": "Point",
    "coordinates": [-73.856077, 40.848447],
    "address-id" (_id)
}
```

#### [Phone Number]

**Actions**: CRUD

**Model**

```
{
   "number" (string),
   "type" (enum["personal", "business", "home"]),
   "owner-type", (enum["company", "person", "user"]),
   "owner-id" (_id)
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
   "address-id" (_id),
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
   "phone-numbers" : ([_id])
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
   "avatar-id" (_id), this is not an asset, rather the id of the image that we save
                       on the users device database,
   "description" (string),
   "type" (enum["user", "community"]),
   "owner-id" (_id), the id of either user or community that created the group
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
   "phone-numbers" : ([_id])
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
   "user-id" (_id),
   "code" (string)
} 
```

### [User]
- Handles operations related to `User` and `Friend` entity

#### [User]

**Actions**: CRUD

**Model**

```
{
   "firstname" (string),
   "lastname" (string),
   "email" (string),
   "status" (enum["active", "inactive"]),
   "address-id" (_id),
   "ar-companies" : ([_id]), optional - The _id of the companies 
   "phone-number" : (_id)
   "images" : ([_id]), this is not an asset, rather the id of the image that we save
                       on the users device database,
   "avatar-id" : (_id) out of above images one will be used as avatar
} 
```

#### [Friend]

**Actions**: CRUD

**Model**

```
{
   "user-id" (_id), the id of the user for which the contact is created
   "friends" ([_id]), the user ids of the user's friends
} 
```