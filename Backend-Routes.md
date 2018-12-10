# Backend Routes
## HTML 
* `GET / StaticPagesController#root`

## API Endpoints

**`users`**
* `POST /api/users` -> Where a user signs up
* `PATCH /api/users/:userId` -> Where a user can edit the profile.

**`session`**
* `POST /api/session` -> Login
* `DELETE /api/session` -> Logout

**`servers`**
* `POST api/server` -> User creates server
* `GET api/server/:serverId` -> Returns a server 
* `PATCH api/server/:serverId` -> User edits a server
* `DELETE api/server` -> User can delete a server 

**`channels`**

* `POST api/channels` -> User create a server
* `PATCH api/channels/:channelId` -> User edit a channel
* `DELETE api/channels/:channelId` -> User can delete a channel 

**`messages`**

* `POST api/messages` -> User can create a message
* `PATCH api/messages/:messageId` -> User can edit a message
* `DELETE api/messages/:messageId` -> User can delete a message