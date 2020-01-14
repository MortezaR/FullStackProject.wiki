**Database Schema**
------
### `users`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, indexed, unique
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`first_name` | string | not null
`last_name` | string | not null
`current_city` | string |
`work_place` | string |
`relationship_status` | string | includes {single, not single}
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
------
### `posts`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`sender_id` | integer | not null, indexed 
`receiver_id` | integer | not null, indexed
`reply_to_id` | integer | 
`body` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* sender_id references users
* receiver_id references users
* reply_to_id references posts
* index on sender_id, unique: true
* index on reciever_id, unique: true
------

### `photos`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null
`photo_id` | integer | not null
`ord` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* user_id references users
------

### `friends`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null
`friend_id` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* user_id references users
* friend_id references users
------

### `friend_requests`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null
`friend_id` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* user_id references users
* friend_id references users
------


[Home](https://github.com/MortezaR/FullStackProject/wiki)