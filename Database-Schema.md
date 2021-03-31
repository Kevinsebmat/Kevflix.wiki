## `users`
| **column name **  | data type | details                   |   |   |
|-------------------|-----------|---------------------------|---|---|
| `id`              | integer   | not null, primary key     |   |   |
| `password_digest` | string    | not null                  |   |   |
| `username`        | string    | not null, indexed, unique |   |   |
| `session_token`   | string    | not null, indexed, unique |   |   |
| `email`           | string    | not null, indexed, unique |   |   |

## `media`

| **column name ** | data type | details                   |   |   |
|------------------|-----------|---------------------------|---|---|
| `content_id`             | integer   | not null, primary key, unique     |   |   |
| `content_title`    | string    | not null                  |   |   |
| `director_id`    | string    | not null, indexed, unique |   |   |
| `body`           | string    | not null, indexed, unique |   |   |