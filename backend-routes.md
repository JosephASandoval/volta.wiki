# Backend Routes

## HTML
* `GET` / `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `products`
* `GET /api/products` - return all products
* `GET /api/products/:id` - return a product

### `session`
* `DELETE /api/session` - log out
* `POST /api/session` - log in

### `cart_items`
* `GET /api/cart_items` - return all cart items
* `POST /api/cart_items` - adds a product to the user's shopping cart
* `PATCH /api/cart_items/:id` - updates the number of items in the user's shopping cart
* `DELETE /api/cart_items/:id` - removes a product from the user's shopping cart

### `reviews`
* `GET /api/reviews` - return all reviews
* `POST /api/reviews` - create a review
* `GET /api/reviews/:id` - return a review
* `DELETE /api/reviews/:id` - remove a review