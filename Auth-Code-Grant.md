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
https://www.google.com/?code=HRbMni0f2507ZkyFWlTUYhjN&state=xyz

Copy code HRbMni0f2507ZkyFWlTUYhjN to step 5
```
5. Get Token
```
Method: POST
http://localhost:3000/oauth/token?client_id=10&client_secret=jhcy2YGrvgDsm4VRVtUESiI96K65gQeXcA2TQCJYZW0J1cYLio&grant_type=authorization_code&code=HRbMni0f2507ZkyFWlTUYhjN&redirect_uri=http://www.google.com
```
6. Response (token)
```
{
    "access_token": "eNrUWduSozYQ/aMtEPZseBxjg6XiUtzE5WXLCGcMEh7XssbA16eEPYmrkk0N8kaTeZdQ6/TROd3NfkCHwiKVVyEYj1B1K9jCY7AkBnyC9JRiA+lf9gPys5S1BTAprE9fYcNGMvAFZeenWNmtYWUbaCwTyD9UFyBgsLpUWYoprF+rAOirMg1enWpZF0Dha9l++1x59UZ1Rzp6a6q5kdPChh1KAz45Uax5kbNw643qaAoPqNsBfMZbdslD+AQbs84A5jG08IjHPEUo5wE3+JUk6jCdDfpTniyVMPH5ORfbQEfSmOdyWud2uRXzOIYC9AxjhPh9Eq2t/Nu+uNHbPGYbWL/2Tv3SQoa6wor5/cYyXTFCTVok7MzPetvjJ31baCXLTRyGt71uBIFtoHVhMVYcg1Vh9V0JMOVncmxsDbdZow9ZqA9k0Ou/rUvRKdbwJU9hlyUBvT8vjK93+z3sv0LqtrsEn0uTx4lRMOEIF7aBQn5HfhaZvoNWuaWeCp7otz0bsy0sXcuTAMeU3fb6C2f4yd14DipdLSzUkWbTkaPTlanLSKUfcsuv7u57+9ZKt7f/AbZrovwqbMt0RbP0yls5+Ma9Z7wf3zc+25rLshTVO+P++zcst0q7H/7EY4rrdoeBnzXhzr99dFVi4cFPgh+7ZFH9DMPbXnXK0T/ehVZeBbsy6atCQwdbQ6Ot8fcIu8JiYykzxoi+P0ZwW2fo7S51FZlvyhXI+d26YYevuNjApLk8fBV3jEXwPeapRD2I4HKGHkzaLxlH1amf//84rl/U+brqf4CG+po736PGPDGHDLxI5KVzmc/LkknVz3ojwkvJfv8CRHhJAD6Qxn2VyUshbwcBKyys5KHEvI8z8q5NeetyC7e53FppEPHNCZMP8ktvTT7BeyJz/FIlgOMoVZcUbz2/9vwAH1o4Qu+9PxFNZn20+cT9kr9wwtleT/OkZ+W115dVgwrVTvI11V841afSVNWJMhFNVYkVHOZzgN5z4PBOn7oI6cBNtwTmO8v7/Gfv1dQIzsfxei4mDRXlqkisqiPio5tyyJKlcp0XCvX4grFuxPjJfVV0rhPevafmvb5PRwEf2E7zUzNYEiuWxVXVmeP/f3GV5RYb8sRVuGeJ+azg+68enO/I46viRf4vwFbAA0Q4Gz0vH61dhPsrsXhHsRnKVLdI9Cx/6YbzORto6FAcg3ifrphcXDcXAR5M50rl65qCB/IvMO8T0qveCR/WK4GeVZCng0iPdc2XUN8qlHcC5s/6pPlTL1bzY7pLEcu04APqP1+wVo1lxql40bN47SdTP9d08biPSnpL0bP6mNbLelf+UkRHr3jI009PPEaJPZRAj3+3juvTv86msNLCo1sX2opF13/UT8mANNKw6/s7IpYlfpWmyhcQ1D1wtt9H40f5tdhqRmT8dv4WnJe28QPsvcgZa6aY3773l8sfAQAA//97OydC",
    "token_type": "bearer",
    "expires_in": 3600,
    "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJQYXlsb2FkIjp7ImlzcyI6IkdvQXV0aDIiLCJzdWIiOiJjb2RlIiwiYXVkIjoiR29BdXRoMi5jb20iLCJleHAiOjE1Nzk0MjIxNTMsImlhdCI6MTU3OTM4NjE1M30sInRva2VuVHlwZSI6InJlZnJlc2giLCJ1c2VySWQiOiJlaHFtciIsImNsaWVudElkIjoxMCwiZ3JhbnQiOiJjb2RlIn0.rE12HV9-2wXVerIQ4JU0U_60mt8_E6B0x15vOQaymaw"
}
```