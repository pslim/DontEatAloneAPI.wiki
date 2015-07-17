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