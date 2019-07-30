## Users

| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, indexed, primary key |
| email           | string    | not null, indexed, unique      |
| username        | string    | not null                       |
| password_digest | string    | not null                       |
| session_token   | string    | not null, indexed, unique      |
| created_at      | datetime  | not null                       |
| updated_at      | datetime  | not null                       |


## Artist

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| name        | string    | not null                       |
| genre       | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


## Playlists

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| title/name  | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


## Songs

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| song        | string    | not null                       |
| ord         | integer   | not null                       |
| band_id     | integer   | not null, indexed, foreign key |
| type        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Joins (songs & playlists)

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| song_id     | integer   | not null, indexed              |
| playlist_id | integer   | not null, indexed              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


## Follows (playlist/user)

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| user_id     | string    | not null, indexed, unique      |
| user        | boolean   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
| followable  | polymorphic  | not null, indexed                       |
