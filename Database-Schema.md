## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `band`            |  string   | not null, indexed         |
| `location`        |  string   |                           |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `band
- index on `session_token, unique: true`

## `albums`

| column name    | data type | details                        |
|:---------------|:---------:|:-------------------------------|
| `id`           | integer   | not null, primary key          |
| `user_id`      | integer   | not null, indexed, foreign key |
| `name`         | string    | not null, indexed              |
| `release_date` | string    | not null, indexed              |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

- `user_id` references `users`
- index on `name`
- index on `user_id`
- index on `release_date`

## `tracks`

| column name   | data type | details                        |
|:--------------|:---------:|:-------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed              |
| `ord`         | integer   | not null, indexed              |
| `lyrics`      | text      |                                |
| `user_id`     | integer   | not null, indexed, foreign key |
| `album_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `user_id` references `users`
- `album_id` references `albums`
- index on `name`
- index on `ord`
- index on `user_id`
- index on `album_id`