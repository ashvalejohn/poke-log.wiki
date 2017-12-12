# Routes

## API Endpoints

### Users
* `POST /api/users` -- signup
* `PATCH /api/users/:id`
* `DELETE /api/users/:id`

### Session
* `POST /api/session` -- login
* `DELETE /api/session` -- logout

### Pokes
* `GET /api/pokes`
* `POST /api/pokes`
* `PATCH /api/pokes/:id`
* `DELETE /api/pokes/:id`

### Bleeds
* `POST /api/bleeds`
* `PATCH /api/bleeds/:id`
* `DELETE /api/bleeds/:id`

---------------

## Frontend Routes
* `/login`
* `/signup`
* `/pokes/new`
* `/pokes` <-- calendar
* `/bleeds` <-- heatmap
* `/settings`