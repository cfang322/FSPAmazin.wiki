# Backend Routes

## HTML
- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### Users
- `GET /api/users` - returns the user information we are looking for
- `POST /api/users` - Sign up for new users

### Session
- `GET /api/session` - restores a user's session
- `POST /api/session` -  logs into a user's new session/account
- `DELETE /api/session` - logs out of a user's session/account

### Products
- `GET /api/products` - returns product information (filtered by data/params).
- `GET /api/products/:id` - returns details of a specific product, such as description/ingredients/etc.

### Cart Items
- `POST /api/cart_items` - adds a product to a user's cart
- `PATCH /api/cart_items/:id` - updates the quantity of a product in a user's cart
- `DELETE /api/cart_items/:id` - removes a product from a user's cart

### Reviews
- `GET /api/reviews` - returns reviews for products
- `GET /api/reviews/:id` - returns review details of a specific product
- `POST /api/reviews` - a user can add a new review for a product
- `PATCH /api/reviews/:id` - a user can edit/update a review that they wrote on a product
- `DELETE /api/reviews/:id` - a user can delete a review they wrote on a product