### `users`

| **column Name**   | **Data Type** | **Details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `name`            | string        | not null                  |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

* index on email, unique: true
* index on session_token, unique: true
* has many listings, reviews and orders
* has one cart

***

### `listings`

| **column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `listing_name`  | string        | not null, indexed              |
| `description`   | text          | not null, indexed              |
| `price`         | float         | not null                       |
| `category_id`   | integer       | not null, indexed              |
| `quantity`      | integer       | not null                       |
| `tags`          | string        | not null                       |
| `shop_id`       | integer       | not null, foreign key, indexed |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on shop_id, category, description, and listing_name
* shop_id references users
* belongs to users
* has one category

***

### `categories`

| **column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `category_name` | string        | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* index on category_name
* has many listings

***

### `orders`

| **column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `buyer_id`      | integer       | not null, foreign key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |
* belongs to user

***

### `order_items`

| **column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `listing_id`    | integer       | not null, foreign key, indexed |
| `shop_id`       | integer       | not null, foreign key, indexed |
| `buyer_id`      | integer       | not null, foreign key, indexed |
| `status`        | string        | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on shop_id, buyer_id, and listing_id
* listing_id references listings
* buyer_id references users
* shop_id references users
* belongs to users

***

### `cart_items`

| **column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `listing_id`    | integer       | not null, foreign key, indexed |
| `buyer_id`      | integer       | not null, foreign key          |
| `quantity`      | integer       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on listing_id
* listing_id references listings
* buyer_id references users
* belongs to users

***

### `reviews`

| **column Name** | **Data Type** | **Details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `buyer_id`      | integer       | not null, foreign key, indexed |
| `rating`        | integer       | not null                       |
| `listing_id`    | integer       | not null, foreign key, indexed |
| `body`          | text          | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on buyer_id and listing_id
* buyer_id references users
* listing_id references listing
* belongs to user



