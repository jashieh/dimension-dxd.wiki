```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "justin"
        serversOwned: [1,2]
      },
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