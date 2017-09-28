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

`chat participant` via `company`

`address` via `company` or `community`

`company` via `community`

`chat` via `community`

### Community
- Community is owned by a `user`
- Community can own the following entities explicitly:
`asset`, `chat`, `address`, `company`

### Company
- Company is owned by a `user` and `community`
- Company can own the following entities explicitly:
`chat participant`, `address` 

