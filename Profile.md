## GET Requests

### Get all profiles
`GET` `http://donteatalone.paigelim.com/api/v1/profiles`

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
        "total_count": 201,
        "total_pages": 7,
        "current_page": 1,
        "limit": 30
    }
}

```

### Get a profile by email
`GET` `http://donteatalone.paigelim.com/api/v1/<email>`

Success Example:

`GET` `http://localhost:8000/api/v1/Carolyne.Luettgen@yahoo.com`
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

## PUT Requests

### Update a profile

`PUT` `http://donteatalone.paigelim.com/api/v1/profiles/<user_id>`

| Parameter             | Type            | Description                                     |
| ----------------------|:---------------:|-------------------------------------------------|
| name                  | String          | The user's name                                 |
| image_url             | String          | The user's display picture                      |
| gender                | Char(1), 'M','F'| The user's gender                               |
| age                   | Integer         | The user's age                                  |
| description           | String          | The user may put a description about themselves |


Success example: 
`PUT` `http://donteatalone.paigelim.com/api/v1/profiles/1?name=blah`

`Status 200`
```json
{
    "message": "User's profile successfully updated.",
    "data": {
        "user": {
            "id": 1,
            "email": "Carolyne.Luettgen@yahoo.com",
            "created_at": "2015-06-14 18:46:30",
            "updated_at": "2015-06-14 18:46:30",
            "profile": {
                "id": 1,
                "user_id": 1,
                "name": "blah",
                "image_url": null,
                "gender": null,
                "age": null,
                "rating": 77,
                "description": null,
                "created_at": "2015-06-14 18:46:46",
                "updated_at": "2015-06-14 19:50:52"
            }
        }
    }
}
```

Fail Example:
`422 Unprocessable`
```
{
    "message": "There were validation errors",
    "errors": {
        "age": [
            "The age must be an integer."
        ]
    }
}
```

Fail Example: 
`404 Not Found`
```
{
    "error": {
        "message": "Resource not found"
    }
}
```

