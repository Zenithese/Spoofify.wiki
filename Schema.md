## Users

| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, indexed, primary key |
| email           | string    | not null, indexed, unique      |
| username        | string    | not null                       |
| password_digest | string    | not null                       |
| session_token   | string    | not null, indexed, unique      |
| paid            | boolean   | not null                       |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |


## Bands

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| band        | string    | not null                       |
| genre       | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


## Playlists

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| playlist    | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| genre       | string    | not null                       |
| live        | boolean   | not null                       |
| album       | boolean   | not null                       |
| release     | datetime  | not null                       |
| rerelease   | datetime  | not null                       |


## Tracks

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| track       | string    | not null                       |
| track_num   | integer   | not null                       |
| playlist_id | integer   | not null, indexed, foreign key |
| band_id     | integer   | not null, indexed, foreign key |
| type        | string    | not null                       |
| release     | datetime  | not null                       |
| rerelease   | datetime  | not null                       |

## Follows (playlist/friends)

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| follow_id   | string    | not null, indexed, unique      |
| person      | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
