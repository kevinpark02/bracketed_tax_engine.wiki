# Postgres Database Schema
## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `fname`           | string    | not null                  |
| `lname`           | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique true`

## `clients`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `email`         | string    | not null, indexed, unique      |
| `fname`         | string    | not null                       |
| `lname`         | string    | not null                       |
| `income`        | integer   | not null                       |
| `accountant_id` | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `[email, accountant_id]`, unique: true
* index on `accountant_id`

## `brackets`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `boundary`      | integer   | not null                       |
| `rate`          | integer   | not null                       |
| `accountant_id` | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `accountant_id`

## `lower_brackets`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `lower_boundary` | integer   | not null                       |
| `lower_rate`     | integer   | not null                       |
| `accountant_id`  | integer   | not null, indexed, foreign key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

* index on `accountant_id`