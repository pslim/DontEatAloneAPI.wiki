## API Endpoints:

[GET all matches](#get-all-matches) - Gets all matches

[GET all matches for a user](#get-all-matches-for-a-user) - Gets all matches that match a user

[POST a new match](#create-a-new-match) - Creates a new match

[PUT a match](#modify-an-existing-preference) - Modify an existing preference (Not used)

[DELETE a match](#delete-an-existing-preference) - Delete an existing match


## GET Requests

### Get all matches
`GET` `http://donteatalone.paigelim.com/api/v1/matches`

### Get all matches for a user
`GET` `http://donteatalone.paigelim.com/api/v1/users/<userId>/matches`

| Parameter        | Type                | Description                                 |
| ---------------- |:-------------------:|:-------------------------------------------:|
| page             | Integer             | Change the page of items returned           |
| limit            | Integer             | Limits the # of items returned              |

Example:

`http://donteatalone.paigelim.com/api/v1/users/2/matches`
```json
{
    "data": {
        "matches": [
            {
                "id": "1",
                "user_id": "1",
                "max_distance": "215",
                "min_age": "16",
                "max_age": "55",
                "min_price": "2",
                "max_price": "62",
                "comment": "Eveniet enim itaque et quo repudiandae mollitia eos sunt esse.",
                "gender": "F",
                "start_time": "2015-06-08 21:24:45",
                "end_time": "2015-06-09 12:44:42",
                "created_at": "2015-06-08 21:24:45",
                "updated_at": "2015-06-08 21:24:45",
                "user": {
                    "id": "1",
                    "email": "wTromp@Nader.com",
                    "created_at": "2015-06-08 21:24:28",
                    "updated_at": "2015-06-08 21:24:28",
                    "profile": {
                        "id": "1",
                        "user_id": "1",
                        "name": "Dr. Adolf Windler PhD",
                        "image_url": "http://lorempixel.com/640/480/cats/?96074",
                        "gender": "F",
                        "age": "22",
                        "rating": "20",
                        "description": "Voluptatem repellendus occaecati est nihil eveniet harum. Ut rem necessitatibus molestias ducimus iste quasi. Quasi rerum quas qui voluptatem non sunt assumenda vel.",
                        "created_at": "2015-06-08 21:24:45",
                        "updated_at": "2015-06-08 21:24:45"
                    }
                }
            },

                   ]
 
    },
    "paginator": {
        "total_count": 199,
        "total_pages": 7,
        "current_page": 1,
        "limit": 30
    }
}

```

## POST Requests

### Create a new match
`POST` `http://donteatalone.paigelim.com/api/v1/matches`

| Parameter        | Type                | Description                                 |
| ---------------- |:-------------------:|:-------------------------------------------:|
| user_id          | Required, Unique    | The user creating the preference            |
| max_distance     | Integer             | The max distance preferred with other users |
| min_age          | Integer             | The min age preferred with other users      |
| max_age          | Integer             | The max age preferred with other users      |
| min_price        | Integer             | The min price preferred                     |
| max_price        | Integer             | The max price preferred                     |
| comment          | String(200)         | A comment that other users can see          |
| gender           | Char(1), 'G', 'F'   | The preferred gender with other users       |
| start_time       | Timestamp           | The start of the user's availability        |
| end_time         | Timestamp           | The end of the user's availability          |

## PUT Requests

### Modify an existing preference

## DELETE Requests

### Delete an existing preference

