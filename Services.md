### Community

Actions: CRUD
- Communities can have groups
- Communities have location 
- Communities have companies

Model

```
{
   "name" (string),
   "location" (_id),
   "groups"  ([_id]),
   "companies" ([_id])
} 
```

### Company

- Companies have loctions
- Companies can be created by representative (AR companies) or system generated
(Police department)

Model

```
{
   "name" (string),
   "location" (_id),
   "type" (enum["rep", "sys"]),
    "representative" : ([_id]), ids of persons,

} 
```
### User

Actions: CRUD
- Persons are just random individuals that are used for different puprposes

### User

Actions: CRUD
- Users have location

### Group

Actions: CRUD
- We have 2 types of groups, user's group and community groups
- Groups have users

### Message

Actions: CRUD
- Messages have 2 types of owners: User and Group


### Location

Actions: CRUD
- Locations have owners

### Asset

Actions: CRD
- Assets belong to community
- Assets have location, description and date
- Assets have different types: image, video, audio

### Entitlement

Endpoints:
- Authorize
- Authenticate
- GetAllowedActions

### Gateway

- All the application routes are exposed here
- Performs Authentication and Authorization
- Based on user permission, will call the factory to perform 
route actions


### Factory

- Is called by Gateway to perform actions
- Calls the respective services to perform the route actions
- Actions vary depending on what a route exposes