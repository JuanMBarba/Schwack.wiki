# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `display name`    | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

## `channels`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
|` description` | string    |                       |
| `dm_channel`     | boolean   | not null                  |

## `messages`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `user_id`     | integer   | not null, indexed, foreign key        |
| `body`        | string    | not null                  |
| `channel_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                  |

## `users_channels`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `user_id`     | integer   | not null, indexed, foreign key       |
| `channel_id`  | integer   | not null, indexed, foreign key       |

