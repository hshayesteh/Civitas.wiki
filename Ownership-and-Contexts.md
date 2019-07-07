## Contexts

We have three types of contexts, `user`, `company` and `community`. When a user registers on Civitas, it automatically assumes the context of a `user`. 
The user can later on create companies or communities and assume the context of those entities as well.

When interacting with gateway, user can be identified by any of the contexts that it has been associated with. 

Look at https://github.com/dambileh/Civitas/issues/42 and https://github.com/dambileh/Civitas/issues/45 to see how context gets used 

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

- User can own the following entities implicitly:

`asset` via `community`

`chat participant` via `company`

`address` via `company` or `community`

`chat` via `community`

### Community
- Community is owned by a `user`
- Community can own the following entities explicitly:
`asset`, `chat`, `address`

### Company
- Company is owned by a `user`
- Company can own the following entities explicitly:
`chat participant`, `address` 

