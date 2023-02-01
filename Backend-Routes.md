## API Endpoints

### `session`
* `GET /api/session` - fetch current logged in user
* `DELETE /api/session` - log out
* `POST /api/session` - log in

### `users`
* `POST /api/users` - create a new user
* `GET /api/users/:id` - fetch a user by ID
* `PATCH /api/users/:id` - update an existing user by ID
* `DELETE /api/users/:id` - delete a user by ID 

### `reservations`
* `GET /api/reservations` - retrieve all reservations
* `GET /api/reservations/:id` - retrieve a reservation by ID
* `POST /api/reservations` - create a new reservation
* `PATCH /api/reservations/:id` - update an existing reservation by ID
* `DELETE /api/reservations/:id` - delete a reservation by ID

### `restaurants`
* `GET /api/restaurants` - retrieve all restaurants
* `GET /api/restaurants/:id` - retrieve a restaurant by ID
* `POST /api/restaurants` - create a new restaurant
* `DELETE /api/restaurants/:id` - delete a restaurant by ID

### `reviews`
* `GET /api/reviews/:id` - retrieve a review by ID
* `POST /api/reviews` - create a new review
* `PATCH /api/reviews/:id` - update an existing review by ID
* `DELETE /api/reviews/:id` - delete a review by ID

### `favorites`
* `GET /api/favorites` - Retrieve all favorites
* `GET /api/favorites/:id` - Retrieve a favorite by ID
* `POST /api/favorites` - Create a new favorite
* `DELETE /favorites/:id` - Delete a favorite by ID