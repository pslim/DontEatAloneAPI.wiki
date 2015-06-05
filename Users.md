## GET Requests

### Get all users
`GET` `http://donteatalone.paigelim.com/api/v1/users`

### Get a user by userId
`GET` `http://donteatalone.paigelim.com/api/v1/users/<userId>`

Example:

`http://donteatalone.paigelim.com/api/v1/users/1`
```json
{
    "id": "1",
    "email": "pslim@uwaterloo.ca",
    "name": "Paige",
    "image_url": "http://lorempixel.com/640/480/cats/?86696",
    "gender": "F",
    "age": "22",
    "rating": "77",
    "description": "Hellooooo",
    "created_at": "-0001-11-30 00:00:00",
    "updated_at": "-0001-11-30 00:00:00"
}
```

## POST Requests

### Create a new user
`POST` `http://donteatalone.paigelim.com/api/v1/users`

| Parameter        | Description    |
| ---------------- |:--------------:|
| email            |required, unique|
| password         |required        |  

  