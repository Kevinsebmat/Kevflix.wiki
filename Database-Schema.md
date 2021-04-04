## `Users`

| **User Table**    | data type | details                   |
|-------------------|-----------|---------------------------|
| `user_id`         | integer   | not null, primary key     |
| `password_digest` | string    | not null                  |
| `user_name`       | string    | not null, indexed, unique |
| `session_token`   | string    | not null, indexed, unique |
| `user_email`      | string    | not null, indexed, unique |
| `user_phone`      | string    | not null, indexed, unique |

## `Media`

| **column name** | data type | details               |
|-----------------|-----------|-----------------------|
| `media_id`      | integer   | not null, primary key |
| `title`         | string    | not null              |
| `genre`         | string    | not null              |
| `year`          | integer   | not null              |
| `description`   | text      | not null              |
| `rating`        | string    | not null              |
| `length`        | string    | not null              |
