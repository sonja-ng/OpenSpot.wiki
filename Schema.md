# Postgres Database Schema

## `users`
| column name  |   | data type |   |details  |
|--------------|---|-----------|---|---------|
|  `id` |   | integer  |   | not null, primary key  |
| `username`  |   | string  |   | not null, indexed, unique  |
| `email`  |   | string  |   | not null, indexed, unique  |
| `password_digest` |   | string  |   | not null  |
| `session_token`   |   | string  |   | not null, indexed, unique |
| `created_at` |   | datetime  |   | not null   |
| `updated_at` |   | datetime  |   | not null   |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reviews`
* `has_many reservations`
* `has_many fav_rests` (fav_rests = favorite restaurants)

## `restaurants`
| column name  |   | data type |   |details  |
|--------------|---|-----------|---|---------|
|  `id` |   | integer  |   | not null, primary key  |
| `name`  |   | string  |   | not null, indexed, unique  |
| `address`  |   | string  |   |  not null |
| `menu` |   | string  |   | not null  |
| `owner_id` |   | integer  |   | not null, indexed, foreign key  |
| `created_at` |   | datetime  |   | not null   |
| `updated_at` |   | datetime  |   | not null   |

* index on `name, unique: true`
* index on `owner_id`
* `has_many reviews`
* `has_many reservations`
* `belongs_to owner`

## `reviews`
| column name  |   | data type |   |details  |
|--------------|---|-----------|---|---------|
|  `id` |   | integer  |   | not null, primary key  |
| `body`  |   | string  |   | not null |
| `rating`  |   | integer  |   | not null |
| `author_id`  |   | integer  |   |  not null, indexed, foreign key |
| `rest_id` |   | integer  |   | not null, indexed, foreign key  |
| `created_at` |   | datetime  |   | not null   |
| `updated_at` |   | datetime  |   | not null   |

* author_id references users
* rest_id references restaurants
* index on `author_id, unique: true`
* index on `rest_id, unique: true`
* `belongs to user`
* `belongs to restaurant`

## `reservations`
| column name  |   | data type |   |details  |
|--------------|---|-----------|---|---------|
|  `id` |   | integer  |   | not null, primary key  |
| `user_id`  |   | integer  |   |  not null, indexed, foreign key |
| `rest_id` |   | integer  |   | not null, indexed, foreign key  |
|   `res_time`      |    |  integer       |    |    not null    |
|   `res_date`      |    |  date       |    |    not null    |
|   `number of people`      |    |  integer       |    |    not null    |
| `created_at` |   | datetime  |   | not null   |
| `updated_at` |   | datetime  |   | not null   |

* user_id references users
* rest_id references restaurants
* index on `user_id, unique: true`
* index on `rest_id, unique: true`
* `belongs to user`
* `belongs to restaurant`

## `fav_restaurants`
| column name  |   | data type |   |details  |
|--------------|---|-----------|---|---------|
|  `id` |   | integer  |   | not null, primary key  |
| `user_id`  |   | integer  |   |  not null, indexed, foreign key |
| `rest_id` |   | integer  |   | not null, indexed, foreign key  |
| `created_at` |   | datetime  |   | not null   |
| `updated_at` |   | datetime  |   | not null   |

* user_id references users
* rest_id references restaurants
* index on `[user_id, rest_id], unique: true`
* `belongs to user`
* `belongs to restaurant` (but restaurants won't be able to see who has favorited them)