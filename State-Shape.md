```js 
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "user1",
                email: "someUser1@gmail.com"
            }
            2: {
                id: 2,
                username: "user2",
                email: "someUser2@gmail.com"
            }

        },
        servers: {
            1: {
                id: 1,
                name: "server1",
                ownerId: 2,
            }
            2: {
                id: 1,
                name: "server2",
                ownerId: 1,
            }
        },
        channels: {
            1: {
                id: 1,
                serverId: 1,
                name: "allUsers",
                type: "text"
            },
            2: {
                id: 1,
                serverId: 1,
                name: "someUsers",
                type: "text"
            }
            3: {
                id: 1,
                serverId: 2,
                name: "bestchannel",
                type: "text"
            }
        },
        messages: {
            1: {
                id: 1,
                authorId: 1,
                body: "Some test body here.",
                channelId: 1
            },
            2: {
                id: 2,
                authorId: 1,
                body: "Some other test body here.",
                channelId: 2
            }
            3: {
                id: 3,
                authorId: 2,
                body: "Something else entirely.",
                channelId: 3
            }
        },
        serverSubscription: {
            1: {
                id: 1,
                userId: 1,
                serverId: 1
            },
            2: {
                id: 2,
                userId: 2,
                serverId: 2
            },
            3: {
                id: 3,
                userId: 2,
                serverId: 1
            }
        }
    },
    ui: {
        loading: true/false
    },
    errors: {
        login: ["Incorrect login credentials"],
        serverName: ["Server name cannot be blank"],
        channelName: ["Channel name cannot be blank"],
        emailError: ["Email is already taken"],
        usernameError: ["Username is already taken."]
    },
    session: {
        {currentUserId: 1}
    }
}