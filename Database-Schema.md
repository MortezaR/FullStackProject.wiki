**Database Schema**
------
### `users`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string | not null, unique
`email` | string | not null, unique
`password_digest` | string | not null
`session_token` | string | not null, unique
`current_city` | string |
`work_place` | string |
`relationship_status` | string | includes {single, not single}
`created_at` | datetime | not null
`updated_at` | datetime | not null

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
------

### `photos`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, unique
`photo_id` | integer | not null, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null
------

### `friends`
**Column Name** | **Data Type** | **Details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, unique
`friend_id` | integer | not null, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null