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

## FriendRequests

* 'GET /api/users/:user_id/request` - get all friend requests for specific user
* `POST /api/users/:user_id/request/:friend_id` - send a friend request
* `DELETE /api/users/:user_id/request/:friend_id` - delete a friend request


[Home](https://github.com/MortezaR/FullStackProject/wiki)