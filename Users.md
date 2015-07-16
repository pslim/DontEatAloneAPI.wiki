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
            "id": 1,
            "email": "Carolyne.Luettgen@yahoo.com",
            "profile": {
                "id": 1,
                "user_id": 1,
                "name": "Miss Lorna Dibbert",
                "image_url": "http://lorempixel.com/640/480/cats/?60132",
                "gender": "F",
                "age": 21,
                "description": "Minus voluptatem quisquam quibusdam sed. A quo sed fugit facilis perferendis dolores molestias. Sit veniam sed fuga aspernatur natus. Quas dignissimos perferendis voluptatibus incidunt nostrum quia possimus rerum."
            }
        },
        {
            "id": 2,
            "email": "tCollins@gmail.com",
            "profile": {
                "id": 2,
                "user_id": 2,
                "name": "Lola Towne",
                "image_url": "http://lorempixel.com/640/480/cats/?16784",
                "gender": "M",
                "age": 28,
                "description": "Nisi qui id totam temporibus quia ipsam. Iusto iusto accusamus iusto similique accusantium et."
            }
        },


    ],
    "paginator": {
        "total_count": 200,
        "total_pages": 7,
        "current_page": 1,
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
        "id": 1,
        "email": "Carolyne.Luettgen@yahoo.com",
        "created_at": "2015-06-14 18:46:30",
        "updated_at": "2015-06-14 18:46:30",
        "profile": {
            "id": 1,
            "user_id": 1,
            "name": "Miss Lorna Dibbert",
            "image_url": "http://lorempixel.com/640/480/cats/?60132",
            "gender": "F",
            "age": 21,
            "rating": 77,
            "description": "Minus voluptatem quisquam quibusdam sed. A quo sed fugit facilis perferendis dolores molestias. Sit veniam sed fuga aspernatur natus. Quas dignissimos perferendis voluptatibus incidunt nostrum quia possimus rerum.",
            "created_at": "2015-06-14 18:46:46",
            "updated_at": "2015-06-14 18:46:46"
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
```json
{
    "user": {
        "id": 201,
        "email": "hi1@email.com",
        "created_at": "2015-06-14 18:54:49",
        "updated_at": "2015-06-14 18:54:49",
        "profile": {
            "id": 200,
            "user_id": 201,
            "name": null,
            "image_url": null,
            "gender": null,
            "age": null,
            "rating": null,
            "description": null,
            "created_at": "2015-06-14 18:54:49",
            "updated_at": "2015-06-14 18:54:49"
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

Example Success:

`PUT` `http://donteatalone.paigelim.com/api/v1/users/1?facebook_id=1`
```json
{
    "message": "User was successfully updated.",
    "data": {
        "user": {
            "id": "1",
            "email": "Bulah.Hettinger@Hoeger.com",
            "facebook_id": "1",
            "created_at": "2015-07-16 06:43:38",
            "updated_at": "2015-07-16 06:45:33"
        }
    }
}
```