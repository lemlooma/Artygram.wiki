# artgram Redux State

```javascript
{
   users: {
      1: {
         id: 1,
         username: "Demo",
         email: "demo@demo.com"
         password: 'password'
      },
      2: {
         id: 2,
         username: "User1",
         email: "user1@demo.com"
         password: 'password'
      },
      3: {
         id: 3,
         username: "user2",
         email: "user2@demo.com"
         password: 'password'
      },
   },
   followers: {
      1: {
         following_id: 1, 
         follower_id: 2
      },
      2: {
         following_id: 2, 
         follower_id: 3
      },
      3: {
         following_id: 3, 
         follower_id: 1
      },
   },
   likes: {
      1: {
         id: 1,
         user_id: 1,
         post_id: 1,
         timestamp:'08/11/2021'
      },
      2: {
         id: 2,
         user_id: 2,
         post_id: 2,
         timestamp:'08/11/2021'
      },
      3: {
         id: 3,
         user_id: 3,
         post_id: 3,
         timestamp:'08/11/2021'
      },
      4: {
         id: 4,
         user_id: 1,
         post_id: 1,
         timestamp:'08/11/2021'
      },
      5: {
         id: 5,
         user_id: 2,
         post_id: 2,
         timestamp:'08/11/2021'
      },
      6: {
         id: 6,
         user_id: 3,
         post_id: 3,
         timestamp:'08/11/2021'
      },
   },
     comments: {
      1: {
         id: 1,
         caption: '',
         user_id: 1,
         post_id: 1,
         timestamp:'08/11/2021'
      },
      2: {
         id: 2,
         caption: '',
         user_id: 2,
         post_id: 2,
         timestamp:'08/11/2021'
      },
      3: {
         id: 3,
         caption: '',
         user_id: 3,
         post_id: 3,
         timestamp:'08/11/2021'
      },
      4: {
         id: 4,
         caption: '',
         user_id: 1,
         post_id: 1,
         timestamp:'08/11/2021'
      },
      5: {
         id: 5,
         caption: '',
         user_id: 2,
         post_id: 2,
         timestamp:'08/11/2021'
      },
      6: {
         id: 6,
         caption: '',
         user_id: 3,
         post_id: 3,
         timestamp:'08/11/2021'
      },
   },
    posts: {
      1: {
         id: 1,
         caption: '',
         user_id: 1,
         pic_url: '',
         timestamp:'08/11/2021'
      },
      2: {
         id: 2,
         caption: '',
         user_id: 2,
         pic_url: '',
         timestamp:'08/11/2021'
      },
      3: {
         id: 3,
         caption: '',
         user_id: 3,
         pic_url: '',
         timestamp:'08/11/2021'
      },
   },

   session: {
      demo: {
         id: 1,
         name: 'Demo'
      },
      user: {
         id: 2,
         name: 'User'
      },
      user2: {
         id: 3,
         name: 'User2'
      }
   },
   errors: [
         "Unauthorized",
         "Incorrect username/password combination",
         "Title cannot exceed 20 characters in length"
      ]
}
```


