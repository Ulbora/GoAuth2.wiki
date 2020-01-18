# Authorization Code Grant Type

1. Authorization
```
Method: GET
http://localhost:3000/oauth/authorize?response_type=code&client_id=10&redirect_uri=http://www.google.com&scope=read&state=xyz
```
2. Login with the follow (GoAuth2User Credentials)
   * username: admin
   * password: admin
3. Click Authorize
4. Response
```
https://www.google.com/?code=**HRbMni0f2507ZkyFWlTUYhjN**&state=xyz

Copy code HRbMni0f2507ZkyFWlTUYhjN to step 5
```
5. Get Token
```
Method: POST
http://localhost:3000/oauth/token?client_id=10&client_secret=jhcy2YGrvgDsm4VRVtUESiI96K65gQeXcA2TQCJYZW0J1cYLio&grant_type=authorization_code&code=HRbMni0f2507ZkyFWlTUYhjN&redirect_uri=http://www.google.com
```