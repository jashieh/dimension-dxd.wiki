```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "justin",
        servers: [1,2]
      },
    }, 
    friends: {
      1: {
        user1_id: 1,
        user2_id: 2,
        pending: false
      },
    },
    pending: {
      1: {
        user1_id: 1,
        user2_id: 2,
        pending: true
      },
    }
    servers: {
      1: {
        id: 1,
        name: "server1"
      }
    },
    serversUsers: {
      1: {
         serverId: 1,
         userId: 1
      },
      2: {
         serverId: 2,
         userId: 1
      }
    },
    channels: {
      1: {
        id: 1,
        serverId: 1,
        name: "channel1"
      },
      2: {
        id: 2,
        serverId: 1,
        name: "channel2"
      }
    },
    messages: {
      1: {
        id: 1,
        body: "message body",
        authorId: 1,    
      },
    },
    messageLikes: {
      1: {
        symbol: "ッ",
        userId: 1,
        messageId: 1,
      },
    },
    messageComments: {
      1: {
        body: "comment to message",
        userId: 1,
        messageId: 1,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
  },
  activeChannel: { channelId: 1 },
  session: { currentUserId: 25 }
}
```