## `Users`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`username`       | string  | not null, indexed, unique
`email`          | string  | not null, indexed, unique
`password_digest`| string  | not null
`session_token`  | string  | not null, indexed, unique

?Online status?


## `servers`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`name`       | string  | not null, indexed
`owner_id`          | integer  | not null


## `server subscriptions`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`server_id`       | integer  | not null, indexed
`user_id`          | integer  | not null, indexed


## `channels`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`name`       | string  | not null
`server_id`          | integer  | not null, indexed


## `messages`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`body`       | string  | not null
`author_id`          | t.integer  | not null, indexed
`server_id`          | t.integer  | not null, indexed


## `direct message channel`

column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key



## `direct message channel sub`
column name |  data type | details  
------------|-------------|---------
`id`             | integer | not null, primary key
`dm_channel_id` | integer| not null, indexed
`user_id`          | string  | not null, indexed

--Two users sharing the same dm channel? normal channel?
