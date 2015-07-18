## GET Requests

### Get all messages sent/retrieved for a user
`GET` `hhttp://donteatalone.paigelim.com/api/v1/users/<user_id>/messages`

Example

`GET` `http://donteatalone.paigelim.com/api/v1/users/4/messages`

```json
{
    "messages": [
        {
            "id": "1",
            "user_id": "2",
            "to_user_id": "4",
            "message": "asdfasdf",
            "created_at": {
                "date": "2015-07-18 06:46:55.000000",
                "timezone_type": 3,
                "timezone": "UTC"
            },
            "profile": {
                "user_id": "2",
                "name": "Tracey Botsford",
                "image_url": "http://lorempixel.com/640/480/cats/?39454",
                "gender": "M",
                "age": "52",
                "likes": "93",
                "dislikes": "27",
                "description": "Libero sint quasi fugiat voluptatibus. Sit delectus voluptatem voluptatem impedit molestiae voluptas. Quis tempora perferendis rerum nisi est eveniet. Saepe cumque ipsam dolore."
            }
        },
        {
            "id": "2",
            "user_id": "2",
            "to_user_id": "4",
            "message": "asdfasdf",
            "created_at": {
                "date": "2015-07-18 06:47:13.000000",
                "timezone_type": 3,
                "timezone": "UTC"
            },
            "profile": {
                "user_id": "2",
                "name": "Tracey Botsford",
                "image_url": "http://lorempixel.com/640/480/cats/?39454",
                "gender": "M",
                "age": "52",
                "likes": "93",
                "dislikes": "27",
                "description": "Libero sint quasi fugiat voluptatibus. Sit delectus voluptatem voluptatem impedit molestiae voluptas. Quis tempora perferendis rerum nisi est eveniet. Saepe cumque ipsam dolore."
            }
        },

    ],
    "paginator": {
        "total_count": 10,
        "total_pages": 1,
        "current_page": 1,
        "next_page": "",
        "prev_page": "",
        "limit": 30
    }
}
```

## POST Requests

### Send a message to another user
`POST` `hhttp://donteatalone.paigelim.com/api/v1/messages`

| Parameter             | Type              | Description                                     |
| ----------------------|:-----------------:|-------------------------------------------------|
| user_id               | Required, Integer | The person sending the message                  |
| to_user_id            | Required, Integer | The person receiving the message                |
| message               | Required, String  | The message                                     |

Example

`POST` `http://donteatalone.paigelim.com/api/v1/messages?user_id=4&to_user_id=234&message=blahblah`

```json
{
    "user_message": {
        "user_id": "4",
        "to_user_id": "234",
        "message": "blahblah",
        "updated_at": "2015-07-18 07:03:05",
        "created_at": "2015-07-18 07:03:05",
        "id": 11
    },
    "message": "Message successfully created."
}
```