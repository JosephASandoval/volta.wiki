## Frontend Routes
+ `/`
  + `Splash`
+ `/login`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/carts/:cartId` - show user's cart items 
  + `CartIndex`
    + `CartIndexItem`
+ `/users/:userId` - user profile including their comments
  + `UserProfileComponent`
  + `CommentIndex`
    + `CommentIndexItem`
+ `/products` - product list and prices
  + `ProductIndex`
    + `ProductIndexItem`
+ `/products/:productId` - product profile that includes prices and comments/reviews
  + `ProductProfileComponent`
  + `CommentIndex`
    + `CommentIndexItem`
+ `/comments/new` - create a comment
  + `CommentForm`
+ `/comments/:commentId` - show a comment
  + `CommentShow`
+ `/comments/:commentId/edit` - update a comment
  + `CommentForm`