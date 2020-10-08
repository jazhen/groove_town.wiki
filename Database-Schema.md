## `users`

| column name       | data type | details                   |
| :---------------- | :-------: | :------------------------ |
| `id`              |  integer  | not null, primary key     |
| `username`        |  string   | not null, indexed, unique |
| `email`           |  string   | not null, indexed, unique |
| `password_digest` |  string   | not null                  |
| `session_token`   |  string   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

## `artists`

| column name   | data type | details                        |
|:--------------|:---------:|:-------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed              |
| `location`    | string    |                                |
| `description` | text      |                                |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `user_id` references `users`
- index on `name`
- index on `user_id`

## `albums`

| column name   | data type | details                        |
|:--------------|:---------:|:-------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed              |
| `description` | text      |                                |
| `artist_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `artist_id` references `artists`
- index on `name`
- index on `artist_id`

## `tracks`

| column name   | data type | details                        |
|:--------------|:---------:|:-------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed              |
| `ord`         | integer   | not null, indexed              |
| `lyrics`      | text      |                                |
| `artist_id`   | integer   | not null, indexed, foreign key |
| `album_id`    | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

- `artist_id` references `artists`
- `album_id` references `albums`
- index on `name`
- index on `ord`
- index on `artist_id`
- index on `album_id`