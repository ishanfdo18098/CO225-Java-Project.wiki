To register through the android app

URL - http://bidcoinco225.tk:8080/api/users/registerNewUser

Request Method - POST

Request Body -> 
```json
{
    "email":"test1123312321@gmail.com",
    "passwd":"password123"
}
```

Response Body -> 
```json
{
    "email": "test1123312321@gmail.com",
    "passwd": "password123",
    "isAdmin": false
}
```

Note - Setting a user as admin must be done manually at the server.