## `HTML`
* `GET /` StaticPagesController#root

## API Endpoints
### `users`
* `GET /api/users/:id` - returns users info
* `POST / api/users` - create new user (sign up)

### `session`
* `POST /api/session` - login (new session)
* `DELETE /api/session` - logout (end current session)

### `restaurants`
* `GET /api/restaurants/search` - list of restaurants filtered by search params, in case user wants to search for restaurant name without restricting the location
* `GET /api/restaurants/:id` - information on a specific restaurant
* `POST /api/restaurants` - create a new restaurant
* `PATCH /api/restaurants/:id` - edit restaurant information

### `cuisines`
* `GET /api/:city_id/restaurants/cuisines/:id` - list of restaurants in a specific cuisine category, city_id should be defaulted 

### `cities`
* `GET /api/cities/:id/restaurants` - list of restaurants in specific city

### `reservations`
* `GET /api/users/:user_id/reservations` - return all reservations of user specified by id
* `GET /api/users/:user_id/reservations/:id` - return a specific reservation of user
* `POST /api/reservations` - create a new reservation
* `PATCH /api/reservations/:id` - edit an existing reservation
* ~~_`DELETE /api/reservations/:id` - delete an existing reservation(?)_~~ 
* will not allow deletion, instead will add a boolean flag in reservations to indicate if cancelled or not (so users can see their cancelled reservations)

### `reviews`
* `GET /api/restaurants/:id/reviews` - return all reviews of a specific restaurant
* `POST /api/reviews` - create a new review
* `PATCH /api/reviews/:id` - edit an existing revied
* `DELETE /api/reviews/:id` - delete an existing review

### `favorites`
* `GET /api/users/:id/favorites` - return list of all favorited restaurant of a specific user
* `POST /api/favorites` - create a new favorite entry
* `DELETE /api/favorites/:id` - remove a favorite entry
