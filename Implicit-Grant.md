# Implicit Grant Type

1. Authorize
```
Method: GET
http://localhost:3000/oauth/authorize?response_type=token&client_id=10&redirect_uri=http://www.google.com&scope=read&state=xyz
```
`
2. Login with the follow (GoAuth2User Credentials)
   * username: admin
   * password: admin
3. Click Authorize
4. Response (authorization)
```
https://www.google.com/?code=A5AJbQYg2508yXMVsER5r8ba&state=xyz
```