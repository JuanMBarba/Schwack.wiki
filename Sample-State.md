# Stack FSP Sample State

```javascript
{
    entities: {
        users: {
            7: {
                id: 7,
                displayName: "Joseph Johnson"
            }
        }

        channels: {
            3: {
                id: 3,
                name: "Default Channel",
                description: "This is the default channel",
                dmChannel: false
            }

            5: {
                id: 5,
                name: "Other Channel",
                description: "This is the other channel",
                dmChannel: false
            }

            7: {
                id: 7,
                name: "DM Channel",
                dmChannel: true
            }
        }

        messages: {
            2: {
                id: 2,
                userId: 7,
                body: "I need help with something",
                channelId: 3,
                createdAt: "2029-03-27 23:53:38 UTC"
            }

            5: {
                id: 5,
                userId: 7,
                body: "I need help with other stuff",
                channelId: 5,
                createdAt: "2029-03-28 23:53:38 UTC"
            }

            7: {
                id: 7,
                userId: 7,
                body: "Can you help me with this?",
                channelId: 7,
                createdAt: "2029-03-29 23:53:38 UTC"
            }
        }

        usersChannels: {
            1: {
                id: 1,
                userId: 7,
                channelId: 3
            }
            2: {
                id: 2,
            ]   userId: 7,
                channelId: 5
            }
            3: {
                id: 3,
                userId: 7,
                channelId: 7
            }
        }

    }

    ui: {
        loading: true / false,
        modal: true / false
    }

    errors: {
        login: ["Incorrect username/password combination"],
        message: ["Message can't be blank"]
    }

    session: {
        currentUserId: 7
    }

}
```