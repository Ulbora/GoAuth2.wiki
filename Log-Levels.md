
### Set Log Level
```
Method: POST

URL: http://localhost:3000/rs/loglevel
```

Request headers Example:
```
Content-Type = application/json
Logging_KEY = 45sdbb2345 //Default and can be changed with env variable
```
Request Body Example:
```
{
	"loglevel": "info"
}
```
Response:
```
{
    "success": true,
    "logLevel": "INFO"
}
```