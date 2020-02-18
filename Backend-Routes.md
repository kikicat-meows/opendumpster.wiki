## `HTML`
* `GET /` StaticPagesController#root

## API Endpoints
### `users`
* `GET /api/users/:id` - returns a user's info
* `POST / api/users` - create new user (sign up)
* `PATCH / api/users/:id` - update existing user info

### `session`
* `POST /api/session` - login (new session)
* `DELETE /api/session` - logout (end current session)

### `restaurants`
* `GET /api/restaurants` - list of restaurants filtered by search params, including keywords, requested date, time, seats & returns list of available restaurants and times
* `GET /api/restaurants/:id` - information on a specific restaurant
* `POST /api/restaurants` - create a new restaurant
* `PATCH /api/restaurants/:id` - edit restaurant information

### `cuisines`
* `GET /api/:city_id/restaurants/cuisines/:id` - list of restaurants in a specific cuisine category, city_id should be defaulted 

### `cities`
* `GET /api/cities/:id` - list of restaurants in specific city

### `reservations`
* `GET /api/users/:user_id/reservations` - return all reservations of user specified by id
* `GET /api/reservations/:id` - return a specific reservation
* `POST /api/reservations` - create a new reservation
* `PATCH /api/reservations/:id` - edit an existing reservation

Note that reservations will not be deleted, but instead will be updated to "cancellation: true" when users cancel their reservation.

### `reviews`
* `GET /api/restaurants/:restaurant_id/reviews` - return all reviews of a specific restaurant
* `POST /api/reviews` - create a new review
* `PATCH /api/reviews/:id` - edit an existing review
* `DELETE /api/reviews/:id` - delete an existing review

### `favorites`
* `GET /api/users/:user_id/favorites` - return list of all favorited restaurant of a specific user
* `POST /api/favorites` - create a new favorite entry
* `DELETE /api/favorites/:id` - remove a favorite entry
