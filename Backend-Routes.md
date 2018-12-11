# Backend Routes
## HTML 
* `GET / StaticPagesController#root`

## API Endpoints

**`users`**
* `POST /api/users` -> Where a user signs up
* `PATCH /api/users/:user_id` -> Where a user can edit the profile.

**`session`**
* `POST /api/session` -> Login
* `DELETE /api/session` -> Logout

**`servers`**
* `POST api/server` -> User creates server
* `GET api/server/:server_id` -> Returns a server 
* `PATCH api/server/:server_id` -> User edits a server
* `DELETE api/server` -> User can delete a server 

**`channels`**

* `POST api/channels` -> User create a channel
* `PATCH api/channels/:channel_id` -> User edit a channel
* `DELETE api/channels/:channel_id` -> User can delete a channel 

**`messages`**

* `POST api/messages` -> User can create a message
* `PATCH api/messages/:message_id` -> User can edit a message
* `DELETE api/messages/:message_id` -> User can delete a message