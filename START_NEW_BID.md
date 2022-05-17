Used by admin to start a new bid.

URL - http://bidcoinco225.tk:8080/api/bids/createBid

Method - POST

Note - Only one bid from one type can be running at any time. (Two bids of Bitcoin cannot be running at the same time)

Sample Request - 
```json 
{
    "email":"ishanfdo1",
    "password":"1234",
    "startDate":"2018-07-14T17:45:55.9483536",
    "endDate":"2018-07-15T17:45:55.9483536",
    "cryptoName":"bitcoin"
}
```

Sample response - 
```json
{
    "email": "ishanfdo1",
    "password": "1234",
    "startDate": "2018-07-14T17:45:55.9483536",
    "endDate": "2018-07-15T17:45:55.9483536",
    "cryptoName": "bitasdfasdfcoin"
}
```