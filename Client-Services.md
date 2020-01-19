
### Add Client
```
Method: POST

URL: http://localhost:3000/rs/client/add
```

Request headers Example:
```
Content-Type = application/json
Authorization = bearer jwttokenFromGoAuth2
clientId = 10
userId = tester (when using Auth code, Implicit, or Password tokens)

```
Request Body Example:
```
{
   "name":"someNewUser",
   "webSite":"www.someNewUser.com",
   "email":"ulbora@ulbora.com",
   "enabled":true,
   "redirectUrls":[
      {
         "uri":"http://www.google.com",
         "clientId":null
      },
      {
         "uri":"http://www.ulboralabs.com",
         "clientId":null
      }
   ]
}
```
Response:
```
{
   "success": true,
   "id": 34
}
```
---
