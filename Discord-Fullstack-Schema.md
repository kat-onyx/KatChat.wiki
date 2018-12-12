## `Users`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`username`       | string  | not null, indexed, unique
`email`          | string  | not null, indexed, unique
`password_digest`| string  | not null
`session_token`  | string  | not null, indexed, unique



## `servers`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`name`       | string  | not null, indexed
`owner_id`          | integer  | not null, indexed

* `owner_id` references `users` table

## `server subscriptions`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`server_id`       | integer  | not null, indexed
`user_id`          | integer  | not null, indexed

* `user_id` references `users` table
* `server_id` references `servers` table
* index on [`user_id`, `server_id`], unique: true

## `channels`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`name`       | string  | not null
`server_id`          | integer  | not null, indexed
* `server_id` references `servers` table

## `messages`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`body`       | string  | not null
`author_id`          | integer  | not null, indexed
`channel_id`          | integer  | not null, indexed

* `channel_id` references `channels` table
* `author_id` references `users` table

## `direct message channel sub`
column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`channel_id` | integer| not null, indexed
`user_id`          | string  | not null, indexed

* index on [`channel_id`, `user_id`], unique true
* `channel_id` references `channels` table
* `user_id` references `users` table

--Association b/w user and channel is determining whether channel is direct message or not.
--Two users sharing the same dm channel? normal channel?
