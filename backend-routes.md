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
* `GET /api/products` - returns all of the products and information of displayed products; also, for the Product Search feature
* `GET /api/products/:id` - shows a specific product and it's information

Note: likes does not include a `GET` route because we will have these routes render the `api/chirps/show.json.jbuilder` view. See [Sample State](https://github.com/JosephASandoval/volta/wiki/sample-state).