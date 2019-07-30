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

## Playlists

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| title       | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


## Songs

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, indexed, primary key |
| title       | string    | not null                       |
| artist_name | string    | not null, indexed, foreign key |
| kind        | string    | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## Playlist_songs

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| song_id     | integer   | not null, indexed              |
| playlist_id | integer   | not null, indexed              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


## Follows

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary_key          |
| playlist_id | integer   | not null, indexed              |
| user_id     | integer   | not null, indexed              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
