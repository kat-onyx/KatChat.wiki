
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
* `/signup`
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
        *`ChannelIndexItems`
* `/servers/:serverId/edit`
    * `ServerShow`
* `/channels/new`
    * `ChannelForm`
* `/channels/:channelId/edit`
    * `ChannelForm`
* `/messages/new`
    * `MessagesForm`
* `/messages/:messageId/edit`
    * `MessagesForm`