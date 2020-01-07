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
`birthday` | date | not null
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
`sender_id` | integer | not null, unique
`receiver_id` | integer | not null, unique
`body` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* sender_id references users
* receiver_id references users
------

### `photos`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, unique
`photo_id` | integer | not null, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* user_id references users
------

### `friends`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, unique
`friend_id` | integer | not null, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* user_id references users
* friend_id references users