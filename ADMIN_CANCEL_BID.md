Admin can cancel a bid at any time

URL - http://bidcoinco225.tk:8080/api/admin/cancelBid/{cryptoName}

Method - GET

Sample request - http://bidcoinco225.tk:8080/api/admin/cancelBid/bitcoin

Sample response - 
```json
{
"cryptoName": "bitcoin",
"whoWonTheBid": "ishanfdo1",
"bidWonPrice": 123
}
```

In case of error - 
```json
{
"cryptoName": "Error",
"whoWonTheBid": "Error",
"bidWonPrice": 0
}
```