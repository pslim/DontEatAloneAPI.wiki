## GET Requests

### Login user
`GET` `http://donteatalone.paigelim.com/api/v1/login`

| Parameter        | Description    |
| ---------------- |:--------------:|
| email            |required        |
| password         |required        |  

Success example:
`GET` `http://donteatalone.paigelim.com/api/v1/login?email=pslim@uwaterloo.ca&password=Password`
```json
{
    "message": "Login successful!",
    "data": {
        "user": {
            "id": 1,
            "email": "pslim@uwaterloo.ca",
            "facebook_token": null,
            "name": "Paige",
            "image_url": "http://lorempixel.com/640/480/cats/?82971",
            "gender": "F",
            "age": 22,
            "rating": 77,
            "description": "Hellooooo",
            "created_at": "-0001-11-30 00:00:00",
            "updated_at": "-0001-11-30 00:00:00"
        }
    }
}
```

Failure example:
`GET` `http://donteatalone.paigelim.com/api/v1/login?email=blahblah&password=blarghh`
```json
{
    "message": "Login failed!"
}
```

### Logout user
`GET` `http://donteatalone.paigelim.com/api/v1/logout`

Example:

`http://donteatalone.paigelim.com/api/v1/logout`
```json
{
    "message": "Logout successful!"
}
```