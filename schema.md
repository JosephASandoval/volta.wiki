# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              |  integer  | not null, primary key     |
| `username`        |   string  | not null, indexed, unique |
| `email`           |   string  | not null, indexed, unique |
| `first_name`      |   string  | not null, indexed         |
| `last_name`       |   string  | not null, indexed         |
| `password_digest` |   string  | not null                  |
| `session_token`   |   string  | not null, indexed, unique |
| `created_at`      |  datetime | not null                  |
| `updated_at`      |  datetime | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `comments`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `body`        |     text  | not null                       |
| `author_id`   |  integer  | not null, indexed, foreign key |
| `product_id`  |  integer  | not null, indexed, foreign key |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |

* `author_id` references `users` table
* index on `user_id`
* `product_id` references `products` table
* index on `product_id`

## `products`

| column name      | data type | details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `name`           | string    | not null, indexed     |
| `price`          | integer   | not null, indexed     |
| `exterior_color` | string    | not null, indexed     |
| `interior_color` | string    | not null, indexed     |
| `wheel_type`     | string    | not null, indexed     |
| `trim`           | string    | not null, indexed     |
| `self_driving`   | boolean   | not null, indexed     |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |

* index on `name`, `price`, `exterior_color`, `interior_color`, `wheel_type`, `trim` and `self_driving`

## `cart_items`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `owner_id`    |  integer  | not null, indexed, foreign key |
| `product_id`  |  integer  | not null, indexed, foreign key |
| `item_count`  |  integer  |                                |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |

* `owner_id` references `users` table
* index on `owner_id`
* `product_id` references `products` table
* index on `product_id`

## `purchased_items`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `owner_id`    |  integer  | not null, indexed, foreign key |
| `product_id`  |  integer  | not null, indexed, foreign key |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |

* `owner_id` references `users` table
* index on `owner_id`
* `product_id` references `products` table
* index on `product_id`