## HTML
  * `GET /` - StaticPagesController#root
## API Endpoints
### `users`
  * `POST /api/users` - sign up
  * `GET /api/users/userId` - gets shop show page
### `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out
### `products`
  * `GET /api/products/:productId` - returns product clicked along with the product's reviews
  * `GET /api/products` - returns product index page
### `categories`
  * `GET /api/categories/:categoryId` - returns products under corresponding category
  * `GET /api/categories` - returns category index page
### `orders`
  * `GET /api/orders/:orderId` - returns order
  * `GET /api/orders` - returns order index filtered by user
### `cart_items`
  * `GET /api/cart_items` - gets current user's cart
  * `PATCH /api/cart_items/:cart_itemId` - updates user's cart
  * `DELETE /api/cart_items/:cart_itemId` - deletes user's cart
  * `POST /api/cart_items` - creates cart for current user
### `reviews`
  * `PATCH /api/reviews/:reviewId` - allows user to update a review they've written
  * `DELETE /api/reviews/:reviewId` - allows user to delete written reviews
  * `POST /api/reviews` - allows user to write a review on products they've purchased