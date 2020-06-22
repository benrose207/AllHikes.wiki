## HTML

* `GET / StaticPagesController#root`


## API Endpoints

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `users`
* `GET /api/users` - returns user information for profile page
* `POST /api/users` - sign up
* `PATCH /api/user/:id` - edit user profile

### `hikes`
* `GET /api/trails` - returns relevant trails (filtered by `data/params`)
* `GET /api/trails/:id` - returns information for a single trail

### `parks`
* `GET /api/parks/:id` - returns information for a single park

### `reviews`
* `GET /api/users/:userId/reviews` - return relevant reviews (filtered by `params`)
* `POST /api/reviews` - create review
* `PATCH /api/reviews/:id` - edit existing review
* `DELETE /api/reviews/:id` - delete existing review

### `photos`
* `GET /api/users/:userId/photos` - return relevant photos (filtered by `params`)
* `POST /api/photos` - create photos