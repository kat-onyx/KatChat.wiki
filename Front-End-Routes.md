
# Front End Routes
* Root
    * App
        * NavBar
        * Main Content
        * Footer

* `/`
    * `splash`
* `/login`
    * `SessionForm`
* `/signup`
    * `SessionForm`
* `/signout`
    * `SessionForm`
* `/users/:userId`
    * `ProfileComponent`
    * `ServerSubIndex`
        * `ServerIndexItem`
    * `FriendsIndex`
        * `FriendsIndexItem`
* `/servers/new`
    * `ServerForm`
* `/servers/:serverId`
    * `ServerShow`
    * `ChannelsIndex`
        * `ChannelIndexItems`
* `/servers/:serverId/edit`
    * `ServerShow`
* `/:serverId/channels/:channelId`
    * `ChannelShow`
    * `MessagesForm`
    * `MessagesIndex`
        * `MessagesIndexItem`
* `/channels/new`
    * `ChannelForm`
* `/channels/:channelId/edit`
    * `ChannelForm`
   