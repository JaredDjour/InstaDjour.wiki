````
{
  entities: {
    users: {
      1:{
        id: 1,
        email: jared.djourabchi@gmail.com,
        username: "Jarjar",
        fullName: "Jared Djourabchi",
        postIds: [1,2,3,4],
        commentIds: [1,2,3,4],
        likedPosts: [5,6,7,8,9,10,11,12],
        profileBio: "DJ-our-ABC-hi",
        followers: [2,3],
        following: [2,3]
      },
      2:{
        id: 2,
        email: ShlomoDjour@gmail.com,
        username: "Shlomo",
        fullName: "Shlomo Djourabchi",
        postIds: [5,6,7,8],
        commentIds: [5,6,7,8],
        likedPosts: [1,2,3,4,9,10,11,12],
        profileBio: "Solomon's the name"
        followers: [1,3],
        following: [1,3]
      },
      3:{
        id: 3,
        email: YehudaDjour@gmail.com,
        username: "Yehuda",
        fullName: "Yehuda Djourabchi",
        postIds: [9,10,11,12],
        commentIds: [9,10,11,12],
        likedPosts: [1,2,3,4,5,6,7,8,9],
        profileBio: "Judah's the name"
        followers: [1,2],
        following: [1,2]
      }
    },
    posts: {
      1: {
        id: 1,
        userId: 3,
        caption: "Nice view with nicer Doggo",
        image_url: ""https://images.unsplash.com/photo-1504208434309-cb69f4fe52b0?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1350&q=80"",
        likingUsers: [2,3],
        commentIds: [2,3]
      },
 2: {
        id: 2,
        userId: 2,
        caption: "Multicolored flower illustration",
        image_url: ""https://images.unsplash.com/photo-1464820453369-31d2c0b651af?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=80"",
        likingUsers: [1,3],
        commentIds: [1,3]
      },
 3: {
        id: 3,
        userId: 1,
        caption: "Hot air balloons!",
        image_url: ""https://images.unsplash.com/photo-1519187903022-c0055ec4036a?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=750&q=80"",
        likingUsers: [1,2]
        commentIds: [1,2]
      }
    },
    comments: {
      1: {
        id: 1,
        authorId: 3,
        postId: 2,
        body: "I am a comment, and I'm self-aware",
        likingUsers: [1,2]
      }
    },
      2: {
        id: 2,
        authorId: 1,
        postId: 3,
        body: "Beautiful",
        likingUsers: [2,3]
      }
    },
      3: {
        id: 3,
        authorId: 2,
        postId: 1,
        body: "Nice",
        likingUsers: [2,3]
      }
    }
  },

  errors: {
    login: ["Incorrect username and/or password"]
  },
  session: { id: 3 }
}
````