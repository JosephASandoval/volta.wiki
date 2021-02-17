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
* `POST /api/comments` - create a comment
* `PATCH /api/comments/:id` - edit a comment
* `DELETE /api/comments/:id` - remove a comment

### `products`
* `GET /api/products` - returns all of the products (similar to homepage)
* `GET /api/products/:id` - shows a specific product and it's information (product show page)
* `POST /api/products` - create a custom product

### `cart_items`
* `POST /api/cart_items` - adds a product to the user's shopping cart
* `PATCH /api/cart_items/:id` - updates the number of items in the user's shopping cart
* `DELETE /api/cart_items/:id` - removes a product from the user's shopping cart

### `purchased_items`
* `GET /api/purchased_items` - returns all of the products a user purchased
* `POST /api/purchased_items` - adds a product to the user's purchase history