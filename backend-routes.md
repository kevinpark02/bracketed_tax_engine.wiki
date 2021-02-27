# Backend Routes

## HTML
* `GET/` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns a user with all its associations
* `POST /api/users` - sign up a user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `clients`
* `POST /api/clients/` - creates a client
* `PATCH /api/clients/:id` - edit a client information
* `DELETE /api/clients/:id` - removes a client

### `brackets`
* `POST /api/brackets/` - creates a bracket (upper boundary)
* `PATCH /api/brackets/:id` - edit a bracket (upper boundary)
* `DELETE /api/brackets/:id` - removes a bracket (upper boundary)

### `lower_brackets`
* `POST /api/lower_brackets/` - creates a bracket (lower boundary) 
* `PATCH /api/lower_brackets/:id` - edit a bracket (lower boundary)
* `DELETE /api/lower_brackets/:id` - removes a bracket (lower boundary)