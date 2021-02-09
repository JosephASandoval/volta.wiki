# Backend Routes

## HTML
* `GET` / `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `comments`
* `GET /api/comments` - returns relevant comments (filtered by `data`/`params`)
* `GET /api/comments/:id` - returns a comment
* `POST /api/comments` - creates a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - remove a comment

### `products`
* `GET /api/products` - returns all of the products (product index/home page)
* `GET /api/products/:id` - shows a specific product and it's information (product show page)

### `cart_items`
* `GET /api/carts` - returns all of the products in the user's shopping cart
* `PATCH /api/carts/:id` - updates the cart number of items