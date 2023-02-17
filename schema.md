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
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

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
| `cost`            | float     | not null                  |
| `num_beds`        | integer   | not null                  |
| `num_baths`       | string    | not null                  |
| `num_guests`      | string    | not null                  |
| `latitude`        | float     | not null                  |
| `longitude`       | float     | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `owner_id`
* `owner_id` has foreign key references Users table

## Reservations
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `guest_id`        | integer   | not null, indexed, unique | 
| `listing_id`      | integer   | not null, indexed, unique |         
| `num_guests`      | integer   | not null                  |
| `check_in`        | datetime  | not null                  |
| `check_out`       | datetime  | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* `guest_id` foreign key references Users table
* `listing id` foreign key references Listings table

## Reviews
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `reviewer_id`     | integer   | not null, indexed, unique | 
| `listing_id`      | integer   | not null, indexed, unique |         
| `title`           | string    | not null                  |
| `body`            | text      | not null                  |
| `cleanliness`     | integer   | not null                  |
| `communication`   | integer   | not null                  |
| `observance`      | integer   | not null                  |
| `location`        | integer   | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* `reviewer_id` foreign key references Users table
* `listing_id` foreign key references Listings table