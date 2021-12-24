# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - signs up a new user and returns profile page for new user
* `GET /api/users/:id` - private profile page for a user that shows their upcoming and past reservations, and a list of their favorited restaurants
* `PATCH /api/users/:id` - allows current user to edit their profile

### `session`
* `POST /api/session` - logs in to user profile page
* `DELETE api/session` - logs out and returns to login page

### `restaurants`
* `POST /api/user/:user_id/restaurants` - allows a user to create new restaurants. Nested under `user` as a restaurant belongs to a user
* `GET /api/restaurants/:id` - restaurant page with information on menu, reviews, calendar, photos
* `PATCH /api/restaurants/:id` - allowing restaurant owner who is current user to edit the restaurant profile
* `GET /api/restaurants/search` - a custom route that shows a list of restaurants that matches a query string

### `reviews`
* `POST /api/restaurants/:rest_id/reviews` - allows logged in users to write new reviews for a restaurant
* `GET /api/restaurants/:rest_id/reviews` - link to list of reviews that will be displayed on a restaurant's page
* `PATCH /api/reviews/:id` - allows users to edit past reviews they have written
* `DELETE /api/reviews/:id` - allows users to delete past reviews they have written

### `reservations`
* `POST /api/restaurants/:rest_id/rsvps` - allows logged in users to create new reservations for a restaurant
* `GET /api/rsvps/:id` - include information of a reservations for a user and restaurant
* `PATCH /api/rsvps/:id` - allows users to edit an upcoming reservation from their profile
* `DELETE /api/rsvps/:id` - allows users to delete an upcoming reservation from their profile

### `favorites`
* `POST /api/restaurants/:rest_id/favorites` - marks a restaurant as favorite
* `DELETE /restaurants/:rest_id/favorites/:id` - unmarks a restaurant as favorite
