# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information of displayed comments
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `Shows`
+ `GET /api/videos` - returns relevant shows (filtered by `data`/`params`)
+ `GET /api/videos/:id` - returns a shows

### `Episdoes`
+ `GET /api/episodes` - returns relevant episodes (filtered by `data`/`params`)
+ `GET /api/episode/:id` - returns episode

### `MyShows`
+ `GET /api/myshows` - returns all of My Shows (filtered by `data`/`params`)
+ `POST /api/myshows` - adds a show to My Shows list
+ `DELETE /api/chirps/:id` - removes a show from My Shows list

### `Show Comments`
+ `POST /api/shows/:show_id/comments` - create a comment for a show
+ `DELETE /api/shows/:show_id/comments` - delete a comment for a show

Note: comments does not include a `GET` route because we will have these routes render the `api/show/show.json.jbuilder` view. See [Sample State](sample-state).