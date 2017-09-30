### [Asset]

```
{
    "type": (enum["image" , "video", "audio"]),
    "addressId" (_id),
    "owner": {
       kind: (enum["user", "community"]),
       item: (_id) the id of the owner
   }
}
```

### [Chat]
```
{
    name: {type: String, required: true},
    description: {type: String, required: false},
    avatarId: {type: String, required: true},
    "owner": {
        kind: (enum["user", "community"]),
        item: (_id) the id of the owner
    },
    "type": enum["friend", "group"],
    "participants" : [(_id) the id of the users who participate in the chat],
    "messageLane" ([_id]) This is a stack where the new messages are added on top.,
}

```

**Message**

```
{
   "content" (string, media),
   "content-type" (enum["text", "media"]),
   "sender": {
       kind: (enum["user", "community"]),
       item: (_id: The senders id )
    }
   "status" (enum["delivered", "sent", "read", "acknowledged", "failed"])
}
```

**Statuses**

```acknowledged```: Means the the Message Hub has received the message

```sent```: Means that the message has been published by the hub

```delivered```: Means that the message has reached the client's device

```read```: Means that message was read by the client

```failed```: Means that the message hub was unable to send the message


### [Chat Participant]

```
{
   "status" : (enum["mute", "unmute"]),
    "owner": {
        kind: (enum["user", "company"]),
        item: (_id) the id of the owner
    },
   "chat": (_id) the id of the chat
}
```

### [Phone number (Embedded)]

```
{
    number: {type: String, required: true},
    type: {type: String, required: true, enum: ["personal", "business", "home"]},
    isPrimary: {type: Boolean, required: false}
}
```

### [Address]
```
  {
    "owner": {
      "kind": {type: String, required: true, enum: ['company', 'person', 'user', 'community']},
      "item": { type: schema.ObjectId, refPath: "owner.kind" }
    },
    "detail": {
      "line1": {type: String, required: true},
      "line2": {type: String, required: false},
      "city": {type: String, required: true},
      "province": {type: String, required: false},
      "state": {type: String, required: false},
      "country": {type: String, required: true},
      "postalCode": {type: String, required: true},
      "type": {type: String, required: true, enum: ['physical', 'postal']}
    },
    "isPrimary": {type: Boolean, required: false},
    "location": {
      "type": {type: String, required: true, enum: ['Point']},
      "coordinates": [{type: Number, required: true}]
    }
  }
```

### [Community]

```
{
   "owner": {
       kind: (enum["user"]),
       item: (_id) the id of the owner
   },
   "name" (string),
   "representatives" : ([person])
   "address" (address),
   "entities" ([Entity]),
} 
```
**Entity**
```
{
   "name" (string),
   "branch" (string),
   "representatives" : ([person])
   "addresses" : ([_id]) ,
   "phoneNumbers" : ([_id])
}
```

### [Company]
```
{
   "name" (string),
   "owner": {
       kind: (enum["user", "community"]),
       item: (_id) the id of the owner
   },
   "branch" (string),
   "type" (enum["es", "ar"]),
   "representatives" : ([person])
   "addresses" : ([_id]) ,
   "phoneNumbers" : ([_id])
}
```

**Types**
- type for now is, ES (emergency services), AR (armed response)


### [Person (embedded)]
```
{
   "name" (string),
   "phoneNumbers" : ([_id]),    
   email: {type: String, required: false},
} 
```

### [Quick Cry]


### [Registration]
```
{
   "userId" (_id),
   "code" (string)
} 
```

### [User]
```
  {
    firstName: {type: String, required: true},
    lastName: {type: String, required: true},
    msisdn: {type: String, required: true},
    email: {type: String, required: false},
    status: {type: String, required: true, enum: ['active',  'inactive']},
    friends: [{ type: schema.ObjectId, ref: 'user'}],
    addresses: [{ type: schema.ObjectId, ref: 'address'}]
  } 
```