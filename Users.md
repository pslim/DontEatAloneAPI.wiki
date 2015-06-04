## GET Requests

### Get all users
`GET` `http://donteatalone.paigelim.com/users`

### Get a user by userId
`GET` `http://donteatalone.paigelim.com/users/<userId>`

Example:

`http://donteatalone.paigelim.com/users/1`


## POST Requests

### Create a new user
`POST` `http://donteatalone.paigelim.com/users`

| Parameter        | Description    |
| ---------------- |:--------------:|
| email            |required, unique|
| password         |required        |  

  