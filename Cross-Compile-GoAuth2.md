# Cross Compiling GoAuth2

Command: env GOOS=**target-OS** GOARCH=**target-architecture** go build -o main *.go

| GOOS - Target Operating System        | GOARCH - Target Platform  |
| ------------- |:-------------:| 
| android      | arm | 
| darwin     | 386      |  
| darwin | amd64      |   
