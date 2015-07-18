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
            "id": "1",
            "user_id": "1",
            "facebook_id": null,
            "invitation_sent": 0,
            "max_distance": "3884",
            "latitude": "29.870586",
            "longitude": "-15.755342",
            "min_age": "15",
            "max_age": "41",
            "min_price": "4",
            "max_price": "66",
            "comment": "Aut ad et omnis inventore cupiditate vel in fugit dolorum accusantium consequatur autem error.",
            "gender": "F",
            "start_time": "2015-07-18 08:31:34",
            "end_time": "2015-07-18 21:42:37",
            "profile": {
                "id": "1",
                "user_id": "1",
                "name": "Mrs. Audie O'Reilly",
                "image_url": "http://lorempixel.com/640/480/cats/?32448",
                "gender": "M",
                "likes": "31",
                "dislikes": "38"
            }
        },
        {
            "id": "2",
            "user_id": "2",
            "facebook_id": null,
            "invitation_sent": 0,
            "max_distance": "3296",
            "latitude": "83.229290",
            "longitude": "-131.483764",
            "min_age": "17",
            "max_age": "28",
            "min_price": "5",
            "max_price": "56",
            "comment": "Accusamus id omnis explicabo dolores nam inventore dolorum doloribus expedita.",
            "gender": "F",
            "start_time": "2015-07-18 08:31:34",
            "end_time": "2015-07-18 21:08:01",
            "profile": {
                "id": "2",
                "user_id": "2",
                "name": "Wilfrid Hansen",
                "image_url": "http://lorempixel.com/640/480/cats/?46419",
                "gender": "M",
                "likes": "83",
                "dislikes": "72"
            }
        },

    ],
    "paginator": {
        "total_count": 999,
        "total_pages": 34,
        "current_page": 1,
        "next_page": "http://donteatalone.paigelim.com/api/v1/matches?page=2",
        "prev_page": "",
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

`http://donteatalone.paigelim.com/api/v1/users/10/matches`

Note: 'Preference' is the user_id's preference, and 'Matches' are all the other people who matched the user_id.

```json
{
    "preference": {
        "id": "4",
        "user_id": "4",
        "facebook_id": null,
        "invitation_sent": 1,
        "max_distance": "4421",
        "latitude": "34.897358",
        "longitude": "-95.961533",
        "min_age": "15",
        "max_age": "26",
        "min_price": "6",
        "max_price": "50",
        "comment": "Minima fuga ipsa omnis laborum voluptatum et est dolor.",
        "gender": "M",
        "start_time": "2015-07-18 08:31:34",
        "end_time": "2015-07-19 03:57:12",
        "profile": {
            "id": "4",
            "user_id": "4",
            "name": "Mr. Coleman Veum V",
            "image_url": "http://lorempixel.com/640/480/cats/?55612",
            "gender": "F",
            "likes": "92",
            "dislikes": "97"
        }
    },
    "matches": [
        {
            "id": "144",
            "user_id": "144",
            "facebook_id": null,
            "invitation_sent": 0,
            "max_distance": "2460",
            "latitude": "46.132277",
            "longitude": "67.036828",
            "min_age": "12",
            "max_age": "26",
            "min_price": "9",
            "max_price": "35",
            "comment": "Est quibusdam consectetur vel fuga quae inventore aut totam atque dolorum nihil veniam.",
            "gender": "M",
            "start_time": "2015-07-18 08:31:34",
            "end_time": "2015-07-18 12:18:29",
            "profile": {
                "id": "144",
                "user_id": "144",
                "name": "Alivia Schmidt DDS",
                "image_url": "http://lorempixel.com/640/480/cats/?97601",
                "gender": "M",
                "likes": "92",
                "dislikes": "92"
            }
        },
        {
            "id": "792",
            "user_id": "792",
            "facebook_id": null,
            "invitation_sent": 1,
            "max_distance": "7543",
            "latitude": "-4.431861",
            "longitude": "-51.013509",
            "min_age": "13",
            "max_age": "29",
            "min_price": "9",
            "max_price": "29",
            "comment": "Dolor ab hic omnis dolorem blanditiis quia quam sint.",
            "gender": "M",
            "start_time": "2015-07-18 08:31:35",
            "end_time": "2015-07-18 12:50:03",
            "profile": {
                "id": "792",
                "user_id": "792",
                "name": "Reece Bode",
                "image_url": "http://lorempixel.com/640/480/cats/?12545",
                "gender": "M",
                "likes": "90",
                "dislikes": "80"
            }
        },

    ],
    "paginator": {
        "total_count": 14,
        "total_pages": 1,
        "current_page": 1,
        "next_page": "",
        "prev_page": "",
        "limit": 15
    }
}
```

### Get a specific match
`GET` `http://donteatalone.paigelim.com/api/v1/matches/<match_id>`

Success Example:

`GET` `http://donteatalone.paigelim.com/api/v1/matches/10`

```json
{
    "match": {
        "id": "10",
        "user_id": "10",
        "facebook_id": null,
        "invitation_sent": 0,
        "max_distance": "9550",
        "latitude": "-54.584506",
        "longitude": "172.551422",
        "min_age": "17",
        "max_age": "27",
        "min_price": "0",
        "max_price": "49",
        "comment": "Perspiciatis est veniam sit illum eveniet voluptas et.",
        "gender": "F",
        "start_time": "2015-07-18 08:31:34",
        "end_time": "2015-07-18 10:06:11",
        "profile": {
            "id": "10",
            "user_id": "10",
            "name": "Kristopher Abbott",
            "image_url": "http://lorempixel.com/640/480/cats/?48587",
            "gender": "M",
            "likes": "64",
            "dislikes": "36"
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