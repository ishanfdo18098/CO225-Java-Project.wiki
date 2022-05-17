To login through the android app

URL - http://bidcoinco225.tk:8080/api/users/login

Request Type - POST

Request Body ->
```
{
    "email":"emailofuser@gmail.com",
    "passwd":"passwordOfUser"
}
```

Response if login is successful -> 
```
{
    "isPasswordCorrect": true,
    "isAdmin": false
}
```

if unsuccesful -> 
```
{
    "isPasswordCorrect": false,
    "isAdmin": false
}
```