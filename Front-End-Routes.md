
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
    * `ChannelShow`
    * `MessagesForm`
    * `MessagesIndex`
        * `MessagesIndexItem`
* `/servers/:serverId/edit`
    * `ServerShow`
* `/channels/new`
    * `ChannelForm`
* `/channels/:channelId/edit`
    * `ChannelForm`
   