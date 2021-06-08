# Postgres Database Schema

## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`            | integer   | not null, primary key     |
| `display_name`    | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

- `users` will have many `messages`
- `users` will have many `channels`

## `channels`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
|` description` | string    |                       |
| `dm_channel`     | boolean   | not null                  |

- `channels` will have many `users`
- `channels` will have many `messages`
- `dm_channel` will be used to make a channel into a DM specific channel
    - will be `true` if it is a DM channel
   - DM's seem to be similar to a private kind of channel

## `messages`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `user_id`     | integer   | not null, indexed, foreign key        |
| `body`        | text    | not null                  |
| `channel_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

- A `message` belongs to a single `user`
    - `user_id` is a foreign key for the `users` table
- A `message` belongs to a single `channel`
    - `channel_id` is a foreign key for the `channels` table

## `memberships`
| column name | data type | details                   |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `user_id`     | integer   | not null, indexed, foreign key       |
| `channel_id`  | integer   | not null, indexed, foreign key       |
- This is a joins table for the `users` and `channels` tables
    - `user_id` is a foreign key for the `users` table
    - `channel_id` is a foreign key for the `channels` table
- This will be used to show which `users` joined which `channels`
- The `user_id` and `channel_id` pair should be unique
    - `user` shouldn't be joined to the same `channel` twice 


