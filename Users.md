## GET Requests

### Get all users
`GET` `http://donteatalone.paigelim.com/api/v1/users`

| Parameter        | Type                | Description                                 |
| ---------------- |:-------------------:|:-------------------------------------------:|
| page             | Integer             | Change the page of items returned           |
| limit            | Integer             | Limits the # of items returned              |


```json
{
    "users": [
        {
            "id": "1",
            "email": "Corwin.Clint@Sipes.com",
            "profile": {
                "id": "1",
                "user_id": "1",
                "name": "Jaida Rath",
                "image_url": "http://lorempixel.com/640/480/cats/?24945",
                "gender": "M",
                "age": "36",
                "likes": "19",
                "dislikes": "9",
                "description": "Et vero in doloremque recusandae nihil odio optio. Provident est velit est temporibus qui. Eveniet rerum vero expedita sit."
            }
        },
        {
            "id": "2",
            "email": "gRoob@gmail.com",
            "profile": {
                "id": "2",
                "user_id": "2",
                "name": "Howard Friesen",
                "image_url": "http://lorempixel.com/640/480/cats/?72782",
                "gender": "F",
                "age": "53",
                "likes": "60",
                "dislikes": "36",
                "description": "Aut eum voluptatem placeat eos ipsum aut. Ipsa possimus nesciunt neque quia expedita sapiente enim. Tempore corporis quibusdam maxime voluptates et. Molestiae odit aperiam tempora impedit consequuntur. Ducimus ducimus tempore necessitatibus et explicabo."
            }
        },
    ],


    "paginator": {
        "total_count": 1000,
        "total_pages": 34,
        "current_page": 1,
        "next_page": "http://donteatalone.paigelim.com/api/v1/users?page=2",
        "prev_page": "",
        "limit": 30
    }
}
```

### Get a user by userId
`GET` `http://donteatalone.paigelim.com/api/v1/users/<userId>`

Example:

`http://donteatalone.paigelim.com/api/v1/users/1`
```json
{
    "user": {
        "id": "1",
        "email": "testing1@gmail.com",
        "facebook_id": null,
        "gcm_token": "fMeOvXgMwok:APA91bFFr4_GH7Le1i-Rrrx2x7s4_IY4jb7poh19zWnrp9fIWuhxI31pxgNsLFOja9LIzaFFOx50lx_L-OqzCBfBWqHkTwaH5mqCT3oi1ZwCAf_u9SQ3iXvpU_R5CGX0NJg6se89OC8Q",
        "profile": {
            "id": "2",
            "user_id": "1",
            "name": "Dustin Kutch",
            "image_url": "http://lorempixel.com/640/480/cats/?20260",
            "gender": "F",
            "age": "26",
            "likes": "21",
            "dislikes": "54",
            "description": "Expedita ea ratione ut nihil accusamus qui et. Id dolor ut totam ad corporis unde similique et."
        }
    }
}
```

## POST Requests

### Create a new user
`POST` `http://donteatalone.paigelim.com/api/v1/users`

| Parameter             | Type            | Description                                     |
| ----------------------|:---------------:|-------------------------------------------------|
| email                 | Required, Unique| The user's email                                |
| password              | Required        | The user's password                             |
| password_confirmation | Required        | User must confirm password                      |
| name                  | String          | The user's name                                 |
| image_url             | String          | The user's display picture                      |
| gender                | Char(1), 'M','F'| The user's gender                               |
| age                   | Integer         | The user's age                                  |
| description           | String          | The user may put a description about themselves |

Example Success(profile fields optional):
`POST` `http://donteatalone.paigelim.com/api/v1/users?email=test1234@email.com&password=Password&password_confirmation=Password`
```json
{
    "user": {
        "id": "1002",
        "email": "test1234@email.com",
        "facebook_id": null,
        "gcm_token": null,
        "created_at": "2015-07-17 20:03:37",
        "updated_at": "2015-07-17 20:03:37",
        "profile": {
            "id": "1001",
            "user_id": "1002",
            "name": null,
            "image_url": null,
            "gender": null,
            "age": null,
            "likes": null,
            "dislikes": null,
            "description": null,
            "created_at": "2015-07-17 20:03:37",
            "updated_at": "2015-07-17 20:03:37"
        }
    },
    "message": "User successfully created."
}
```

Fail example:
```json
{
    "message": "There were validation errors",
    "errors": {
        "password_confirmation": [
            "The password confirmation field is required."
        ]
    }
}
```

## PUT Requests

### Update a user
`PUT` `http://donteatalone.paigelim.com/api/v1/users/<user_id>`

| Parameter             | Type            | Description                                     |
| ----------------------|:---------------:|-------------------------------------------------|
| facebook_id           | Integer         | The user's Facebook id                          |
| gcm_token             | String          | The user's gcm token                            |

Example Success:

`PUT` `http://donteatalone.paigelim.com/api/v1/users/1?facebook_id=1`
```json
{
    "message": "User was successfully updated.",
    "data": {
        "user": {
            "id": "1",
            "email": "testing1@gmail.com",
            "facebook_id": "1",
            "gcm_token": null,
            "created_at": "2015-07-17 19:58:43",
            "updated_at": "2015-07-17 20:06:01"
        }
    }
}
```