## GET Requests

### Get all meetings for a user
`GET` `http://donteatalone.paigelim.com/api/v1/users/<user_id>/meetings`

Example

`GET` `http://donteatalone.paigelim.com/api/v1/users/4/meetings`

```json
{
    "meetings": [
        {
            "id": "1",
            "user_id1": "4",
            "user_id2": "144",
            "created_at": "2015-07-18 16:58:26",
            "updated_at": "2015-07-18 16:58:26"
        },
        {
            "id": "2",
            "user_id1": "4",
            "user_id2": "792",
            "created_at": "2015-07-18 16:59:22",
            "updated_at": "2015-07-18 16:59:22"
        },
        {
            "id": "3",
            "user_id1": "4",
            "user_id2": "351",
            "created_at": "2015-07-18 17:05:41",
            "updated_at": "2015-07-18 17:05:41"
        },
        {
            "id": "4",
            "user_id1": "1",
            "user_id2": "4",
            "created_at": "2015-07-18 17:11:44",
            "updated_at": "2015-07-18 17:11:44"
        }
    ],
    "paginator": {
        "total_count": 4,
        "total_pages": 1,
        "current_page": 1,
        "next_page": "",
        "prev_page": "",
        "limit": 30
    }
}
```

## DELETE Requests

### Delete a Meeting(End the meeting)

`DELETE` `http://donteatalone.paigelim.com/api/v1/meetings/<meeting_id>`

Example:

`DELETE` `http://donteatalone.paigelim.com/api/v1/meetings/1`

```json
{
    "message": "Meeting has been successfully deleted."
}
```
