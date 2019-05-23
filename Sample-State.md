````
{
  entities: {
    users: {
      1:{
        id: 1,
        email: jared.djourabchi@gmail.com,
        username: "Jarjar",
        photo_ids: [1,2,3,4],
        comment_ids: [1,2,3,4],
        liked_photos: [5,6,7,8,9,10,11,12],
        profile_bio: "DJ-our-ABC-hi",
        followers: [2,3],
        following: [2,3]
      },
      2:{
        id: 2,
        email: ShlomoDjour@gmail.com,
        username: "Shlomo",
        photo_ids: [5,6,7,8],
        comment_ids: [5,6,7,8],
        liked_photos: [1,2,3,4,9,10,11,12],
        profile_bio: "Solomon's the name"
        followers: [1,3],
        following: [1,3]
      },
      3:{
        id: 3,
        email: YehudaDjour@gmail.com,
        username: "Yehuda",
        photo_ids: [9,10,11,12],
        comment_ids: [9,10,11,12],
        liked_photos: [1,2,3,4,5,6,7,8,9],
        profile_bio: "Judah's the name"
        followers: [1,2],
        following: [1,2]
      }
    },
    photos: {
      1: {
        id: 1,
        user_id: 3,
        caption: "Nice view with nicer Doggo",
        image_url: ""https://images.unsplash.com/photo-1504208434309-cb69f4fe52b0?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1350&q=80"",
        liking_users: [2,3]
      },
 2: {
        id: 2,
        user_id: 2,
        caption: "Multicolored flower illustration",
        image_url: ""https://images.unsplash.com/photo-1464820453369-31d2c0b651af?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=1000&q=80"",
        liking_users: [1,3]
      },
 3: {
        id: 3,
        user_id: 1,
        caption: "Hot air balloons!",
        image_url: ""https://images.unsplash.com/photo-1519187903022-c0055ec4036a?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=750&q=80"",
        liking_users: [1,2]
      }
    },
    comments: {
      1: {
        id: 1,
        author_id: 3,
        photo_id: 2,
        body: "I am a comment, and I'm self-aware",
      }
    },
      2: {
        id: 2,
        author_id: 1,
        photo_id: 3,
        body: "Beautiful",
      }
    },
      3: {
        id: 3,
        author_id: 2,
        photo_id: 1,
        body: "Nice",
      }
    }
  },

  ui: {
      notifications
  },
  errors: {
    login: ["Incorrect username and/or password"]
  },
  session: { id: 3 }
}
````