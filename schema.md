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

## `reviews`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `content`     |     text  | not null                       |
| `rating`      |  integer  | not null                       |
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
| `name`           | string    | not null              |
| `price`          | float     | not null              |
| `exterior_color` | string    | not null              |
| `interior_color` | string    | not null              |
| `wheel_type`     | string    | not null              |
| `trim`           | string    | not null              |
| `self_driving`   | boolean   | not null              |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |

## `cart_items`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          |  integer  | not null, primary key          |
| `user_id`     |  integer  | not null, indexed, foreign key |
| `product_id`  |  integer  | not null, indexed, foreign key |
| `quantity`    |  integer  | not null,                      |
| `created_at`  |  datetime | not null                       |
| `updated_at`  |  datetime | not null                       |

* `user_id` references `users` table
* index on `user_id`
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