
### Add Client Allowed URI (For Super Users only)
```
Method: POST

URL: http://localhost:3000/rs/clientAllowedUriSuper/add
```

Request headers Example:
```
Content-Type = application/json
Authorization = bearer jwttokenFromGoAuth2WithSuperUser
clientId = 10
userId = tester (when using Auth code, Implicit, or Password tokens)

```
Request Body Example:
```
{
   "uri":"www.ulboralabs.com",
   "clientId":616   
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

