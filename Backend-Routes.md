# Backend Routes

## HTML

* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users/:id` - returns user's profile
* `POST /api/users` - creates an account
* `PATCH /api/users/:id` - update user's info

### `session`

* `POST /api/session` - login
* `DELETE /api/session` - logout

### `restaurants`

* `GET /api/restaurants` - get all restaurants
* `GET /api/restaurants/:id` - get restaurants and all of its info


### `transactions`

* `GET /api/transactions/:id` - returns a past transaction
* `POST /api/transactions` - completes transaction


### `reviews`

* `POST /api/reviews` - creates a review
* `DELETE /api/reviews/:id` - deletes a review




