+ `Root`
  + `App`
    + `NavBar`
    +  Main Components
    + `Footer`

+ `/`
   + If Logged in show feed:
      + `PostIndex`
         + `PostIndexItem`
   + If logged out show signup form container
+ `/Login`
    + `SessionForm`
+ `/Signup`
    + `SessionForm`
+ `/users/:userId`
  + `UserProfile`
  + `UserProfileIndex`
    + `UserProfileIndexItem`
+ `/post/new`
  + `PostForm`
+ `/posts/:postId`
  + `PostShow`
    + `AddCommentForm`
+ `/post/:postId/edit`
  + `PostForm`