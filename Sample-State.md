```javascript
{
  entities: {
    posts: {
      1: {
        id: 1,
        body: "bluebirds like blueberries",
        senderId: 5,
        receiverId: 5,
        replyTo_id: null
      },
      2: {
        id: 2,
        body: "bluebirds also like blue potatoes",
        senderId: 10,
        receiverId: 5,
        replyTo_id: 1
      },
      3: {
        id: 3,
        body: "bluebirds are more like fruit",
        senderId: 2,
        receiverId: 3,
        replyTo_id: null
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        postsId: [1, 3],
        friendsId: [2, 3],
        friendRequests: [4],
        photos: [url, url],
        current_city : San Francisco 
      }
    },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```



[Home](https://github.com/MortezaR/FullStackProject/wiki)