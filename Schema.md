# Postgres Database Schema

## `hikes`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `summary`        | text      | not null                  |
| `description`    | text      |                           |
| `contact`        | text      |                           |
| `distance`       | float     | not null                  |
| `elevation_gain` | integer   | not null                  |
| `route_type`     | string    | not null                  |
| `longitude`      | float     | not null                  |
| `latitude`       | float     | not null                  |
| `difficulty`     | string    | not null                  |
| `name`           | string    | not null, indexed, unique |
| `park_id`        | integer   | not null, indexed         |

## `parks`

| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `summary`        | text      | not null                  |
| `description`    | text      |                           |
| `contact`        | text      |                           |
| `distance`       | float     | not null                  |
| `elevation_gain` | integer   | not null                  |
| `route_type`     | string    | not null                  |
| `longitude`      | float     | not null                  |
| `latitude`       | float     | not null                  |
| `difficulty`     | string    | not null                  |
| `name`           | string    | not null, indexed, unique |
| `park_id`        | integer   | not null, indexed         |

## `users`


## `reviews`

