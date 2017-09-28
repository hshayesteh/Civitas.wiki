## Contexts

We have two types of contexts, `user` and `company`. We a user registers on Civitas, it automatically assumes the context of a `user`. The user can later on create companies and and assume the context of those companies as well.

When interacting with gateway, user can be identified by any of the contexts that it has been associated with. 


## Ownership

### User
- User does not have an owner.
- User and can own the following entities explicitly:

`asset`

`chat`
`chat participant`
`address`
`community`
`company`

- User and can own the following entities implicitly:
`asset` via `community`

### Company
Company is owned by a user and can own the following entities:
`chat participant`, `address`, 

### Community
Company is owned by a user and can own the following entities:
`asset`, `chat`, `address`, `company`


