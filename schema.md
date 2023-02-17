## Users
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## Listings
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `owner_id`        | bigint    | not null, indexed, foreign key |
| `title`           | string    | not null                  |
| `description`     | text      | not null                  |
| `address`         | string    | not null                  |
| `city`            | string    | not null                  |
| `state`           | string    | not null                  |
| `state`           | string    | not null                  |
| `state`           | string    | not null                  |
| `state`           | string    | not null                  |
| `state`           | string    | not null                  |
| `state`           | string    | not null                  |