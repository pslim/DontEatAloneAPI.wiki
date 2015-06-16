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
            "max_distance": "7700",
            "latitude": "-56.708953",
            "longitude": "62.257230",
            "distance": null,
            "min_age": "16",
            "max_age": "31",
            "min_price": "10",
            "max_price": "97",
            "comment": "Eum vero et dignissimos aut ullam rerum possimus quis voluptas tenetur commodi magni.",
            "gender": "M",
            "start_time": "2015-06-16 03:56:53",
            "end_time": "2015-06-16 04:00:09",
            "profile": {
                "id": "1",
                "user_id": "1",
                "name": "Dr. London Witting I",
                "image_url": "http://lorempixel.com/640/480/cats/?29836",
                "gender": "F",
                "likes": "89",
                "dislikes": "17"
            }
        },
        {
            "id": "2",
            "user_id": "2",
            "max_distance": "2350",
            "latitude": "70.800907",
            "longitude": "55.257786",
            "distance": null,
            "min_age": "13",
            "max_age": "60",
            "min_price": "10",
            "max_price": "40",
            "comment": "Assumenda quo ut molestias aut quis sint autem ea sint ipsum.",
            "gender": "M",
            "start_time": "2015-06-16 03:56:53",
            "end_time": "2015-06-16 23:56:50",
            "profile": {
                "id": "2",
                "user_id": "2",
                "name": "Prof. Gaylord Rohan",
                "image_url": "http://lorempixel.com/640/480/cats/?44240",
                "gender": "M",
                "likes": "11",
                "dislikes": "17"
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
        "id": "10",
        "user_id": "10",
        "max_distance": "3828",
        "latitude": "-86.284648",
        "longitude": "-13.282674",
        "distance": null,
        "min_age": "16",
        "max_age": "28",
        "min_price": "0",
        "max_price": "50",
        "comment": "Odit et qui et consequuntur temporibus aut illum officia vero nemo assumenda.",
        "gender": "M",
        "start_time": "2015-06-16 03:56:53",
        "end_time": "2015-06-16 09:46:01",
        "profile": {
            "id": "10",
            "user_id": "10",
            "name": "Mr. Barney Will",
            "image_url": "http://lorempixel.com/640/480/cats/?25773",
            "gender": "F",
            "likes": "97",
            "dislikes": "83"
        }
    },
    "matches": [
        {
            "id": "413",
            "user_id": "413",
            "max_distance": "5153",
            "latitude": "-71.794353",
            "longitude": "-135.657826",
            "distance": 2271.6234775433,
            "min_age": "13",
            "max_age": "32",
            "min_price": "1",
            "max_price": "34",
            "comment": "Quo voluptate et enim soluta omnis accusantium alias autem cupiditate cupiditate.",
            "gender": "M",
            "start_time": "2015-06-16 03:56:54",
            "end_time": "2015-06-16 05:16:28",
            "profile": {
                "id": "413",
                "user_id": "413",
                "name": "Dr. Don Collier",
                "image_url": "http://lorempixel.com/640/480/cats/?95650",
                "gender": "M",
                "likes": "100",
                "dislikes": "85"
            }
        },
        {
            "id": "925",
            "user_id": "925",
            "max_distance": "8074",
            "latitude": "-60.298905",
            "longitude": "-43.911683",
            "distance": 2953.9484421482,
            "min_age": "17",
            "max_age": "53",
            "min_price": "9",
            "max_price": "30",
            "comment": "Laudantium repudiandae dolore assumenda mollitia ullam quae cupiditate neque est.",
            "gender": "M",
            "start_time": "2015-06-16 03:56:54",
            "end_time": "2015-06-16 07:18:57",
            "profile": {
                "id": "925",
                "user_id": "925",
                "name": "Dillon Swift V",
                "image_url": "http://lorempixel.com/640/480/cats/?40699",
                "gender": "M",
                "likes": "31",
                "dislikes": "17"
            }
        }
    ],
    "paginator": {
        "total_count": 2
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
        "id": "10",
        "user_id": "10",
        "max_distance": "3828",
        "latitude": "-86.284648",
        "longitude": "-13.282674",
        "distance": null,
        "min_age": "16",
        "max_age": "28",
        "min_price": "0",
        "max_price": "50",
        "comment": "Odit et qui et consequuntur temporibus aut illum officia vero nemo assumenda.",
        "gender": "M",
        "start_time": "2015-06-16 03:56:53",
        "end_time": "2015-06-16 09:46:01",
        "profile": {
            "id": "10",
            "user_id": "10",
            "name": "Mr. Barney Will",
            "image_url": "http://lorempixel.com/640/480/cats/?25773",
            "gender": "F",
            "likes": "97",
            "dislikes": "83"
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