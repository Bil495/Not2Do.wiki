Returns a token for the user.

### URL

`/login`

### Method

`POST`

### Data Params

```
{
  "username" : "x",    // String
  "password" : "x"     // String
}
```

### Success Response

* Code: 200 OK
* Content:
```
{
  "status": "success",
  "user":
    {
      "name": "x",
      "surname": "x",
      "username": "x",
      "email": "x@x"
     }
}
```
 
### Error Response

* Code: 401 Unauthorized
* Content:
```
{
  "status": "error",
  "message": "Invalid username or password!"
}
```

### Sample Calls

```
curl -H "Content-Type: application/json" -H "Accept: application/json" -X POST -d '{"username":"x","password":"x"}' https://not2do.herokuapp.com/login
```