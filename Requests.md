## GET Requests

### Get all requests for a user
`GET` `http://donteatalone.paigelim.com/api/v1/requests/<user_id>/retrieved`

Example

`GET` `http://donteatalone.paigelim.com/api/v1/requests/1/retrieved`

`Match` is the match preference of the person who sent the request

`Profile` is the profile of the person who sent the request

```json
{
    "requests": [
        {
            "id": "4",
            "user_id": "4",
            "to_user_id": "923",
            "match_id": "923",
            "match": {
                "latitude": "34.897358",
                "longitude": "-95.961533",
                "max_distance": "4421",
                "min_age": "15",
                "max_age": "26",
                "min_price": "6",
                "max_price": "50",
                "gender": "M",
                "comment": "Minima fuga ipsa omnis laborum voluptatum et est dolor.",
                "start_time": "2015-07-18 08:31:34",
                "end_time": "2015-07-19 03:57:12"
            },
            "profile": {
                "id": "4",
                "user_id": "4",
                "name": "Mr. Coleman Veum V",
                "image_url": "http://lorempixel.com/640/480/cats/?55612",
                "gender": "F",
                "age": "44",
                "likes": "92",
                "dislikes": "97",
                "description": "Similique sed esse qui culpa a corrupti totam. Aut expedita velit molestias molestias eligendi dolore dolor."
            }
        }
    ],
    "paginator": {
        "total_count": 1,
        "total_pages": 1,
        "current_page": 1,
        "next_page": "",
        "prev_page": "",
        "limit": 30
    }
}
```

## POST Requests

### Create a new request(invite another user)
`POST` `http://donteatalone.paigelim.com/api/v1/requests`

| Parameter             | Type              | Description                                     |
| ----------------------|:-----------------:|-------------------------------------------------|
| user_id               | Required, Integer | The person sending the request                  |
| to_user_id            | Required, Integer | The person receiving the request                |
| match_id              | Required, Integer | The match used to send the request              |

Example

`POST` `http://donteatalone.paigelim.com/api/v1/requests?to_user_id=923&user_id=4&match_id=923`

`Match` is the match preference of the person who sent the request

`Profile` is the profile of the person who sent the request

```json
    "request": {
        "id": 4,
        "user_id": "4",
        "to_user_id": "923",
        "match_id": "923",
        "match": {
            "latitude": null,
            "longitude": null,
            "max_distance": null,
            "min_age": null,
            "max_age": null,
            "min_price": null,
            "max_price": null,
            "gender": null,
            "comment": null,
            "start_time": null,
            "end_time": null
        },
        "profile": {
            "id": "4",
            "user_id": "4",
            "name": "Mr. Coleman Veum V",
            "image_url": "http://lorempixel.com/640/480/cats/?55612",
            "gender": "F",
            "age": "44",
            "likes": "92",
            "dislikes": "97",
            "description": "Similique sed esse qui culpa a corrupti totam. Aut expedita velit molestias molestias eligendi dolore dolor."
        }
    },
    "message": "Request successfully created."
}
```
### Accept a request

`POST` `http://donteatalone.paigelim.com/api/v1/requests/<request_id>/accept`

Example

`POST` `http://donteatalone.paigelim.com/api/v1/requests/2/accept`

```json
{
    "meeting": {
        "user_id1": "4",
        "user_id2": "351",
        "updated_at": "2015-07-18 17:05:41",
        "created_at": "2015-07-18 17:05:41",
        "id": 3
    },
    "message": "User's request was successfully accepted. Meeting has been created."
}
```

## DELETE Requests

### Cancel/Reject a request

`DELETE` `http://donteatalone.paigelim.com/api/v1/requests/<request_id>`

Example:

`DELETE` `http://donteatalone.paigelim.com/api/v1/requests/4`

```json
{
    "message": "Request has been successfully deleted."
}
```
