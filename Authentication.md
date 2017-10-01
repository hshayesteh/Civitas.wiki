## JWT
We are going to be making use of https://github.com/auth0/node-jsonwebtoken to generate JWT tokens.

JWTs generally have three parts: a header, a payload, and a signature. 

### Header
The header identifies which algorithm is used to generate the signature, and looks something like this:
`header = '{"alg":"HS256","typ":"JWT"}'`
`HS256` indicates that this token is signed using `HMAC-SHA256`

### Payload
The payload contains the claims to make:
`payload = '{"loggedInAs":"admin","iat":1422779638}'`

As suggested in the JWT spec, a timestamp called iat (issued at) is installed.

### Signature
The signature is calculated by base64url encoding the header and payload and concatenating them with a period as a separator.


To put it all together, the signature is base64url encoded. The three separate parts are concatenated using periods:
token = encodeBase64Url(header) + '.' + encodeBase64Url(payload) + '.' + encodeBase64Url(signature) 

token is now: 

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJsb2dnZWRJbkFzIjoiYWRtaW4iLCJpYXQiOjE0MjI3Nzk2Mzh9.gzSraSYS8EXBxLN_oWnFSRgCzcmJmMjLiuyu5CSpyHI
```

## Entitlement Service

`Entitlement` service is responsible for managing the operations related to `JWT`, that is `Token Generation`, `Token Verification` and `Refreshing Token` as well as managing `Role Based Access Control` in our application

### Workflows
#### [Token Generation](https://github.com/auth0/node-jsonwebtoken#jwtsignpayload-secretorprivatekey-options-callback)
Client confirms the registration, on successful confirmation, `Gateway` requests an authentication token from `Entitlement` and will return that to the client

#### [Token Verification](https://github.com/auth0/node-jsonwebtoken#jwtverifytoken-secretorpublickey-options-callback)
When a user sends a request to an API that requires authentication, it needs to pass the authentication inside the header. `Gateway` then talks to `Entitlement` to verify the token

#### [Token Refresh](https://github.com/auth0/node-jsonwebtoken#refreshing-jwts)
If client receives a token expired error, it can attempt to automatically refresh the token by sending a second request to `Gateway`. `Gateway` then forwards the request to `Entitlement` and on success will return the new token back to the client

#### Token Regeneration
If the client loses the token (due to phone or app cache reset or something), user will receve a new confirmation code via SMS and needs to complete the confirmation process again.