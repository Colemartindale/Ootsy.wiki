### Users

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

***

### Product

| **column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `product_name`  | string        | not null, indexed     |
| `description`   | text          | not null, indexed     |
| `price`         | float         | not null              |
| `category`      | string        | not null, indexed     |
| `quantity`      | integer       | not null              |
| `shop_id`       | integer       | not null, foreign key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

* index on shop_id
* shop_id references users

***

### Orders

| **column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `product_id`    | integer       | not null, foreign key |
| `shop_id`       | integer       | not null, foreign key |
| `buyer_id`      | integer       | not null, foreign key |
| `category`      | string        | not null, indexed     |
| `status`        | string        | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

index on shop_id, buyer_id, and product_id
product_id references products
buyer_id references users
shop_id references users



