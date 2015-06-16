## API Endpoints:

[GET all matches](#get-all-matches) - Gets all matches

[GET all matches for a user](#get-all-matches-for-a-user) - Gets all matches that match a user

[GET a specific match](#get-a-specific-match) - Gets a specific match

[POST a new match](#create-a-new-match) - Creates a new match

[PUT a match](#modify-an-existing-preference) - Modify an existing preference (Not used)

[DELETE a match](#delete-an-existing-preference) - Delete an existing match


## GET Requests

### Get all matches
`GET` `http://donteatalone.paigelim.com/api/v1/matches`

| Parameter        | Type                | Description                                 |
| ---------------- |:-------------------:|:-------------------------------------------:|
| page             | Integer             | Change the page of items returned           |
| limit            | Integer             | Limits the # of items returned              |


```json
{
    "matches": [
        {
            "user_id": 1,
            "max_distance": 406,
            "min_age": 15,
            "max_age": 45,
            "min_price": 2,
            "max_price": 61,
            "comment": "Eius est dolor dolores minus voluptatem quisquam quibusdam sed vel a.",
            "gender": "F",
            "start_time": "2015-06-11 18:03:55",
            "end_time": "2015-06-11 20:51:09",
            "user": {
                "id": 1,
                "email": "Carolyne.Luettgen@yahoo.com",
                "profile": {
                    "id": 1,
                    "user_id": 1,
                    "name": "Miss Lorna Dibbert",
                    "image_url": "http://lorempixel.com/640/480/cats/?60132",
                    "gender": "F",
                    "rating": 77
                }
            }
        },
        {
            "user_id": 2,
            "max_distance": 323,
            "min_age": 10,
            "max_age": 40,
            "min_price": 5,
            "max_price": 39,
            "comment": "Veniam sed fuga aspernatur natus earum quas dignissimos perferendis.",
            "gender": "F",
            "start_time": "2015-06-11 18:03:55",
            "end_time": "2015-06-12 01:02:34",
            "user": {
                "id": 2,
                "email": "tCollins@gmail.com",
                "profile": {
                    "id": 2,
                    "user_id": 2,
                    "name": "Lola Towne",
                    "image_url": "http://lorempixel.com/640/480/cats/?16784",
                    "gender": "M",
                    "rating": 88
                }
            }
        },

 ],
    "paginator": {
        "total_count": 199,
        "total_pages": 7,
        "current_page": 1,
        "limit": 30
    }
}
```

### Get all matches for a user
`GET` `http://donteatalone.paigelim.com/api/v1/users/<userId>/matches`

Note: Currently does not check distance for matching

| Parameter        | Type                | Description                                 |
| ---------------- |:-------------------:|:-------------------------------------------:|
| page             | Integer             | Change the page of items returned           |
| limit            | Integer             | Limits the # of items returned              |

Example:

`http://donteatalone.paigelim.com/api/v1/users/4/matches`
```json
{
    "preference": {
        "user_id": 4,
        "max_distance": 217,
        "min_age": 16,
        "max_age": 22,
        "min_price": 8,
        "max_price": 97,
        "comment": "Ducimus nihil laudantium nihil autem omnis cum molestiae.",
        "gender": "F",
        "start_time": "2015-06-14 18:46:46",
        "end_time": "2015-06-15 03:19:04",
        "profile": {
            "id": 4,
            "user_id": 4,
            "name": "Chelsea Bernhard",
            "image_url": "http://lorempixel.com/640/480/cats/?11206",
            "gender": "F",
            "rating": 88
        }
    },
    "matches": [
        {
            "user_id": 176,
            "max_distance": 317,
            "min_age": 15,
            "max_age": 53,
            "min_price": 9,
            "max_price": 83,
            "comment": "Occaecati dolorem ut rerum accusantium eos nihil.",
            "gender": "F",
            "start_time": "2015-06-14 18:46:46",
            "end_time": "2015-06-14 23:10:56",
            "profile": {
                "id": 176,
                "user_id": 176,
                "name": "Vernie Leuschke",
                "image_url": "http://lorempixel.com/640/480/cats/?25413",
                "gender": "F",
                "rating": 44
            }
        }
    ],
    "paginator": {
        "total_count": 1,
        "total_pages": 1,
        "current_page": 1,
        "limit": 15
    }
}
```

### Get a specific match
`GET` `http://donteatalone.paigelim.com/api/v1/matches/<match_id>`

Success Example:

`GET` `http://donteatalone.paigelim.com/api/v1/matches/3`

```json
{
    "match": {
        "id": "3",
        "user_id": "3",
        "max_distance": "172",
        "min_age": "10",
        "max_age": "43",
        "min_price": "2",
        "max_price": "45",
        "comment": "Dignissimos molestiae voluptatem autem ut qui vero reiciendis.",
        "gender": "M",
        "start_time": "2015-06-15 01:54:37",
        "end_time": "2015-06-15 14:37:44",
        "profile": {
            "id": "3",
            "user_id": "3",
            "name": "Levi Hirthe",
            "image_url": "http://lorempixel.com/640/480/cats/?73418",
            "gender": "F",
            "rating": "24"
        }
    }
}
```

## POST Requests

### Create a new match
`POST` `http://donteatalone.paigelim.com/api/v1/matches`

| Parameter        | Type                             | Description                                     |
| ---------------- |:--------------------------------:|:-----------------------------------------------:|
| user_id          | Required, Unique                 | The user creating the preference                |
| max_distance     | Required, Integer                | The max distance preferred with other users     |
| min_age          | Required, Integer                | The min age preferred with other users          |
| max_age          | Required, Integer                | The max age preferred with other users          |
| min_price        | Required, Integer                | The min price preferred                         |
| max_price        | Required, Integer                | The max price preferred                         |
| comment          | String(200)                      | A comment that other users can see              |
| gender           | Required, Char(1), 'M', 'F', 'N' | The preferred gender with other users(N is None)|
| start_time       | Required, Timestamp(Y-m-d h:i:s) | The start of the user's availability            |
| end_time         | Required, Timestamp(Y-m-d h:i:s) | The end of the user's availability              |

start_time/end_time example: 2015-06-14 18:46:00    (Will make this better later)

Success: Status 200
```json
{
    "match": {
        "user_id": "10",
        "longitude": "33",
        "latitude": "33",
        "max_distance": "10000",
        "min_age": "10",
        "max_age": "100",
        "min_price": "0",
        "max_price": "1000",
        "start_time": "2000-01-01 00:00:00",
        "end_time": "2020-01-01 00:00:00",
        "comment": null,
        "gender": "N",
        "updated_at": "2015-06-16 18:50:18",
        "created_at": "2015-06-16 18:50:18",
        "id": 1003
    },
    "message": "Match successfully created."
}
```

Fail:  Status 422
```json
{
    "message": "There were validation errors",
    "errors": {
        "user_id": [
            "The user id has already been taken."
        ],
        "min_age": [
            "The min age field is required."
        ],
        "max_age": [
            "The max age field is required."
        ]
    }
}
```

## DELETE Requests

### Delete an existing preference
`DELETE` `http://donteatalone.paigelim.com/api/v1/matches/<match_id>`

Success Example:

`DELETE` `http://donteatalone.paigelim.com/api/v1/matches/1`

`STATUS 200 OK`
```json
{
    "message": "Match has been successfully deleted."
}
```

Fail Example:

`STATUS 404 Not Found`

```json
{
    "error": {
        "message": "Resource not found"
    }
}
```
