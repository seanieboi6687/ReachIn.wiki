```js
{
   entities: {
        users: {
                1: {
                   id: 1, 
                   email: "sample1@email.com",
                   firstName: 'Samplefirst',
                   lastName: 'Samplelast',
                   birthday: '1996-10-09',
                   bio: 'my-bio',
                   coverSrc: 'img-source-url'
                }
        },
        posts: {
              1: {
                  id: 1,
                  authorId: 1,
                  profileUserId: 1,
                  body: 'sample-post 1',
                  photoSrc: 'photo-source-url1',
                  likes: []
              },   
              2: {
                  id: 2,
                  authorId:1,
                  profileUserId: 2,
                  body: 'sample-post 2',
                  photoSrc: 'photo-source-url2',
                  likes: []
              }
        },
        comments: {
              1: {
                   id: 1,
                   authorId: 1,
                   postId: 1, 
                   body: 'comment-body1',
                   likes: [],
              },
              2: {
                   id: 2,
                   authorId: 2,
                   postId: 2,
                   body: 'comment-body2',
                   likes: [],
              }
        },
        connections: {
              1: {
                   id: 1,
                   connectionId: 1,
                   userId: 2
              },
              2: {
                   id: 2,
                   connectionId: 2,
                   userId: 3
              }
        },
        likes: {
              1: {
                   id: 1,
                   likeableId: 1,
                   likeableType: 'Post', 
                   likerId: 1
              },
              2: {
                   id: 2,
                   likeableId: 1,
                   likeableType: 'Comment', 
                   likerId: 1
              }
        }
    },
    session: { currentUserId: 1 },
    errors: {
        email: ["Email is invalid."],
        password: ["Password is invalid."]
    },
    ui: {
        loading: true/false,
        modal: true/false
    },


}
```