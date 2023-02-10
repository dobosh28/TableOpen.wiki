## API Endpoints

### `users`
* `POST /api/users` - create a new user
* `GET /api/users/:id` - fetch a user by ID
* `PATCH /api/users/:id` - update an existing user by ID

### `session`
* `GET /api/session` - fetch current logged in user
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out


### `reservations`
* `GET /api/reservations` - retrieve all reservations
* `GET /api/reservations/:id` - retrieve a reservation by ID
* `POST /api/reservations` - create a new reservation
* `PATCH /api/reservations/:id` - update an existing reservation by ID
* `DELETE /api/reservations/:id` - delete a reservation by ID

### `restaurants`
* `GET /api/restaurants` - retrieve all restaurants
* `GET /api/restaurants/:id` - retrieve a restaurant by ID

### `reviews`
* `GET /api/reviews/ - retrieve reviews pertaining to the restaurant or user
* `POST /api/reviews` - create a new review
* `PATCH /api/reviews/:id` - update an existing review by ID
* `DELETE /api/reviews/:id` - delete a review by ID

### `favorites`
* `GET /api/users/:user_id/favorites` - Retrieve all favorites for a particular user
* `GET /api/favorites/:id` - Retrieve a favorite by ID
* `POST /api/favorites` - Create a new favorite
* `DELETE /favorites/:id` - Delete a favorite by ID