
### Validate JWT Token from inside microservices
```
Method: POST

URL: http://localhost:3000/rs/token/validate
```

Request headers Example:
```
Content-Type = application/json

```
Request Body Example:
```
{
   "userId":null,
   "clientId": 10,
   "role":"superAdmin",
   "url":"/ulbora/rs/client/update",
   "scope":null,
   "accessToken":"eNrUWduOo0YQ/aKsuJhd8ThjDO4WlwVMc3mJTDNjA43HCTtg+PqoGSZypKw0FEmP9r26qTpVdepU8zTgc27R0isxikYkuyVq0SXQ6BZ9RfU1IVusf3kasJ8mrM0Vs0bV9Rtq2EgHblB0fkKko4FKe4vHIkb8oiq3GMsvwXOqYpZZ5LWw2DnfO9zmXMQ+t9nnkikX1mmwG7fLQ9Sihmz4R51DpHoHf+MYJ9kL+/IYmxKqXm7ugWquQVWnirTnsC8LS/8zi7XoKXlkqHop09itssQdUdmXqXK7ZrEmhfxb1a63t/hCG/O14EE1bnuMyWth6hVtSM3tjrHZ0oEHjrvcIiSq2Yiqa/40YGOOJcyVGwuj6b7B2/Zl1OhtFqKv6OLK1CKDHwc/jvGGx/h+5jG3bl2hkJoQjOezkmdELapnH3Zmm1u6msUBieq69ErUFfGtzFV8tlU82spst9VlagXnworu78fBhNejbu/b0p9jnvyK2I5j5lSnFjEeU8QxH4vkkdHarPOYvXKc3s/48a3N1YJlJgnD+SzH+mexcLxtlbRpow9pqA900GWqkMFWXZYmuDpu0V2Msy97qf0f8JSd6gGC5yVLfHFYHpx+AZYDx8ZWClYIxXEHwfGcWQJxNE7KAhxnHvI7qpAzbdyX+/vnuPvn8Pbt77jNqf/nGNDG3uIJX343VUmfJfgxs+RrXqKfYMXms77Kc/GvsfDclLqcW7ijza6jF6d75ytbCVhuESkLBeZ9XJB3dcpbl1mkzZKAicMzGlwAnhMm5A0PWzHrTFw/SZ5Bf4F+otpijhfLS5JnnBbUJxmzBHVF8linQuvT3zigfr9dqSpyDu2k5fx5Z5fgazTh8kkYhx/HuEhcRku9zuIbE6qbDkiGzKhP4NSbWwJqln/DMkXOKMkz0HIufcPpMOWuFMyrB6T8V32WxkEtUrdA5uyd3XB8n7fi60R2DifIzB2z2BxS5SRSx47L565Q/SJP8S2cu7nFRrHawF+e7zs72rDP4QeDwmaEQiSR88ELfwVNg7TluzWgl8K7Om0+6tuDtnYOgHdCiL9GDajLYD+9rZmBRuG7oXZfp+lHOcpwYG9pyor5BKqDXQ/AdfruWw0IqlejBr2vzFob8KZW3/f9+aO85IQrNUoI4XuIr77mDhAOfcsXaNcG5Z0qyzkUwvOgfPfgt58Quv8B67KE+EnqY4JZqnI9UovkT8mD6OV/6KcaokmAvj7AuV7kDD08yOu4XlRf+RpE38191R4TV1Ded8DdP4LszkAdkq7uI+B7GtDfNb0kTIsM6/pIaM+ra3UzaHeG4Tqu9VVcX+1W6Hvgv2hY/jeQWs3i4EobUhVvmlQgp/oQTmWZxYYsdiWhO8nhYVi/Q/98piaJ9IVK52EfOr//MP8gpdVesd59/w2PzqbI85feJN8vPtslOPKfo78CAAD//01VJiU="
}
```
Response:
```
{
    "valid": true
}
```