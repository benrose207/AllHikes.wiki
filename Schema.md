# Postgres Database Schema

### Table of Contents
* [hikes](https://github.com/benrose207/AllHikes/wiki/Schema#hikes)
* [parks](https://github.com/benrose207/AllHikes/wiki/Schema#parks)
* [users](https://github.com/benrose207/AllHikes/wiki/Schema#users)
* [reviews](https://github.com/benrose207/AllHikes/wiki/Schema#reviews)
* [photos](https://github.com/benrose207/AllHikes/wiki/Schema#photos)
* [tags](https://github.com/benrose207/AllHikes/wiki/Schema#tags)
* [taggable](https://github.com/benrose207/AllHikes/wiki/Schema#taggable)
* [features](https://github.com/benrose207/AllHikes/wiki/Schema#features)
* [hike_features](https://github.com/benrose207/AllHikes/wiki/Schema#hike_features)
* [helpful_links](https://github.com/benrose207/AllHikes/wiki/Schema#helpful_links)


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
* `park_id` references `parks` table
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
* `privacy, default: false` 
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
| `hike_id`       | integer   | not null, indexed  foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `user_id`
* `user_id` references `user` table
* index on `hike_id`
* `hike_id` references `hike` table


## `photos`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `caption`    | string    |                                |
| `user_id`    | integer   | not null, indexed, foreign key |
| `hike_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `user_id`
* `user_id` references `user` table
* index on `hike_id`
* `hike_id` references `hike` table


## `tags`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `type`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |


## `taggable`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `tag_id`        | integer   | not null, indexed, foreign key |
| `taggable_id`   | integer   | not null, indexed, foreign key |
| `taggable_type` | string    | not null                       |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `tag_id`
* `tag_id` references `tags` table
* index on `taggable_id`
* polymorphic association with `hikes` and `reviews` tables. `taggable_id` and `taggable_type` reference these two tables.
* `[tag_id, taggable_id, taggable_type], unique: true`


## `features`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |


## `hike_features`

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `hike_id`    | integer   | not null, indexed, foreign_key |
| `feature_id` | integer   | not null, indexed, foreign_key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `hike_id`
* `hike_id` references `hikes` table
* index on `feature_id`
* `feature_id` references` features tables
* `[hike_id, feature_id], unique: true`


## helpful_links
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `url`        | string    | not null                       |
| `type`       | string    | not null                       |
| `park_id`    | integer   | not null, indexed, foreign_key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `park_id`
* `park_id` references `parks` table
