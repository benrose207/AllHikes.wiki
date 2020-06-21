# Postgres Database Schema

### Table of Contents
* [hikes](https://github.com/benrose207/AllHikes/wiki/Schema#hikes)
* [parks](https://github.com/benrose207/AllHikes/wiki/Schema#parks)
* [users](https://github.com/benrose207/AllHikes/wiki/Schema#users)
* [reviews](https://github.com/benrose207/AllHikes/wiki/Schema#reviews)
* [photos](https://github.com/benrose207/AllHikes/wiki/Schema#photos)
* [trail conditions](https://github.com/benrose207/AllHikes/wiki/Schema#trail-conditions)
* [trail condition tagging](https://github.com/benrose207/AllHikes/wiki/Schema#trail-condition-tagging)


## `hikes`

| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `name`           | string    | not null, indexed, unique      |
| `summary`        | text      | not null                       |
| `description`    | text      |                                |
| `contact`        | text      |                                |
| `distance`       | float     | not null                       |
| `elevation_gain` | integer   | not null                       |
| `route_type`     | string    | not null                       |
| `lng`            | float     | not null                       |
| `lat`            | float     | not null                       |
| `difficulty`     | string    | not null                       |
| `usage`          | string    |                                |
| `park_id`        | integer   | not null, indexed, foreign key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `park_id`
* index on `name, unique: true`


## `parks`

| column name     | data type | details               |
|-----------------|-----------|-----------------------|
| `id`            | integer   | not null, primary key |
| `name`          | string    | not null              |
| `state`         | string    | not null              |
| `country`       | string    | not null              |
| `acreage`       | integer   |                       |
| `contact`       | string    |                       |
| `helpful_links` | array     |                       |
| `description`   | text      | not null              |
| `summary`       | text      | not null              |
| `park_type`     | string    |                       |
| `lat`           | float     | not null              |
| `lng`           | float     | not null              |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |


## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `first name`      | string    | not null                  |
| `last name`       | string    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `city`            | string    |                           |
| `state`           | string    |                           |
| `country`         | string    |                           |
| `about_me`        | text      |                           |
| `privacy`         | boolean   | not null, default false   |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* note: user will also have profile picture, stored using ActiveStorage


## `reviews`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `rating`        | integer   | not null                       |
| `review`        | text      | not null                       |
| `activity`      | string    | not null                       |
| `activity_date` | date      | not null                       |
| `user_id`       | integer   | not null, indexed, foreign key |
| `trail_id`      | integer   | not null, indexed  foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `user_id`
* index on `trail_id`


## `photos`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `caption`    | string    |                                |
| `user_id`    | integer   | not null, indexed, foreign key |
| `trail_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `user_id`
* index on `trail_id`


## `trail conditions`

| column name          | data type | details                   |
|----------------------|-----------|---------------------------|
| `id`                 | integer   | not null, primary key     |
| `trail_condition`    | string    | not null, indexed, unique |
| `created_at`         | datetime  | not null                  |
| `updated_at`         | datetime  | not null                  |

* index on `trail_condition, unique: true`


## `trail condition tagging`

| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| `id`                 | integer   | not null, primary key          |
| `review_id`          | integer   | not null, indexed, foreign key |
| `trail_condition_id` | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

* index on `review_id`
* index on `trail_condition_id`
* index on `[review_id, trail_condition_id], unique: true`
