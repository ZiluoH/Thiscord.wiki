# Database Schema
## `user`
|**column name**|**data type**|**details**|
|-------|-----|-------|
|`id`|integer|not null, primary key|
|`username`|string|not null, indexed, unique|
|`email`|string|not null, indexed, unique|
|`password_digest`|string|not null|
|`session_token`|string|not null, indexed, unique|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `server`
|**column name**|**data type**|**details**|
|-------|-----|-------|
|`id`|integer|not null, primary key|
|`name`|string|not null, indexed, unique|
|`admin_id`|integer|not null, foreign key|
|`created_at`|datetime|not null|
|`updated_at`|datetime|not null|

*`admin_id` references `users`