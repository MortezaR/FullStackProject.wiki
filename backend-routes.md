# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

## Session

* `POST /api/session` - log in
* `DELETE /api/session` - log out

## Posts

* `GET /api/posts` - returns relevant posts (filtered by data/params)
* `GET /api/posts/:id` - returns post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

likes
POST /api/chirps/:chirp_id/likes - like a chirp
DELETE /api/chirps/:chirp_id/likes - unlike a chirp