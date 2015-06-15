## API Endpoints:
[POST Like User](#like-a-user) - Increment a user's like count.

[POST Dislike User](#dislike-a-user) - Increment a users' dislike count.

### Like a user
`POST` `http://donteatalone.paigelim.com/api/v1/users/<user_id>/like`

Success Example:

`200 OK`

`POST` `http://donteatalone.paigelim.com/api/v1/users/1/like`
```json
{
    "message": "User's rating has been updated."
}
```

Fail Example(User does not exist):

`404 Not Found`

```json
{
    "error": {
        "message": "Resource not found"
    }
}
```


### Dislike a user
`POST` `http://donteatalone.paigelim.com/api/v1/users/<user_id>/dislike`

Success Example:

`200 OK`

`POST` `http://donteatalone.paigelim.com/api/v1/users/1/dislike`
```json
{
    "message": "User's rating has been updated."
}
```

Fail Example(User does not exist):

`404 Not Found`
```json
{
    "error": {
        "message": "Resource not found"
    }
}
```

