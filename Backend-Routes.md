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
  * `GET /api/products/:productId` - returns product clicked
### `orders`
  * `GET /api/orders/:orderId` - returns order
  * `GET /api/orders` - returns order index filtered by user
### `cart_items`
  * `GET /api/cart_items` - gets current user's cart
  * `PATCH /api/cart_items/:cart_itemId` - updates user's cart
  * `DELETE /api/cart_items/:cart_itemId` - deletes user's cart
  * `POST /api/cart_items` - creates cart for current user
### `reviews`
  * `GET /api/reviews` - shows reviews for current product
  * `PATCH /api/reviews/:reviewId` - allows user to update a review they've written
  * `DELETE /api/reviews/:reviewId` - allows user to delete written reviews
  * `POST /api/reviews` - allows user to write a review on products they've purchased