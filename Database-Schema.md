## `Users`

| **column name**   | data type | details               |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `email`           | string    | not null              |
| `password_digest` | string    | not null              |
| `session_token`   | integer   | not null              |


## `Movies`

| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `media_id`      | integer   | not null, primary key |
| `title`         | string    | not null              |
| `genre`         | string    | not null              |
| `year`          | integer   | not null              |
| `description`   | text      | not null              |
| `maturity_rating`        | string    | not null              |
| `description`        | string    | not null              |

## `Genres`

| **column name** | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, indexed, primary key |
| `genre_type`    | string    | not null                       |

## `List_movies`

| **column name** | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, indexed, primary key |
| `list_id`       | integer   | not null, indexed, foreign key |
| `movie_id`      | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null        

## `List`

| **column name** | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, indexed, primary key |
| `user_id`       | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                  