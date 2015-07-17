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
            "id": "2",
            "user_id": "2",
            "to_user_id": "1",
            "match": {
                "latitude": "42.516594",
                "longitude": "-1.790099",
                "max_distance": "2732",
                "min_age": "16",
                "max_age": "37",
                "min_price": "9",
                "max_price": "11",
                "gender": "M",
                "comment": "Id et error vero non ut qui amet adipisci.",
                "start_time": "2015-07-17 20:00:16",
                "end_time": "2015-07-18 01:11:12"
            },
            "profile": {
                "id": "3",
                "user_id": "2",
                "name": "Georgianna Medhurst DVM",
                "image_url": "http://lorempixel.com/640/480/cats/?76789",
                "gender": "M",
                "age": "11",
                "likes": "0",
                "dislikes": "76",
                "description": "Earum repellat deleniti molestiae quas qui aut consectetur. Et et dolore eaque repellendus est omnis. Quae maxime mollitia quo rerum. Dolorum vitae id delectus non enim nemo repudiandae."
            }
        },
        {
            "id": "3",
            "user_id": "3",
            "to_user_id": "1",
            "match": {
                "latitude": "48.459324",
                "longitude": "-72.591288",
                "max_distance": "4813",
                "min_age": "18",
                "max_age": "23",
                "min_price": "5",
                "max_price": "85",
                "gender": "F",
                "comment": "Et magni ipsam nihil hic numquam qui fugiat sint aut beatae.",
                "start_time": "2015-07-17 20:00:16",
                "end_time": "2015-07-18 00:57:54"
            },
            "profile": {
                "id": "4",
                "user_id": "3",
                "name": "Desiree Hagenes",
                "image_url": "http://lorempixel.com/640/480/cats/?81311",
                "gender": "M",
                "age": "18",
                "likes": "33",
                "dislikes": "53",
                "description": "Ut omnis qui quam rem reprehenderit. Necessitatibus velit laboriosam saepe. Magni deleniti aut doloremque."
            }
        }
    ],
    "paginator": {
        "total_count": 2,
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

Example

`POST` `http://donteatalone.paigelim.com/api/v1/requests?user_id=10&to_user_id=1`

`Match` is the match preference of the person who sent the request

`Profile` is the profile of the person who sent the request

```json
{
    "request": {
        "id": 3,
        "user_id": "10",
        "to_user_id": "1",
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
            "id": "11",
            "user_id": "10",
            "name": "Etha Stehr",
            "image_url": "http://lorempixel.com/640/480/cats/?71257",
            "gender": "F",
            "age": "36",
            "likes": "58",
            "dislikes": "60",
            "description": "Qui rerum quas qui veniam ipsam itaque. Non quis ex libero exercitationem in ipsam. Sed qui dolor nihil necessitatibus ullam."
        }
    },
    "message": "Request successfully created."
}
```