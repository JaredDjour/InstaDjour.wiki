# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - retrieves all users' information
+ `GET /api/users/:id` - retrieves a user's information
+ `POST /api/users` - signs up a user
+ `PATCH /api/users` - edits a user's information

### `session`
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

### `posts`
+ `GET /api/posts` - content feed / post index
+ `GET /api/users/:id/posts` - user's post index
+ `GET /api/posts/:id` - shows a specific post
+ `POST /api/posts/ ` - uploads a new post
+ `PATCH /api/posts/:id` - edits a post
+ `DELETE /api/posts/:id` - deletes a post

### `comments`
+ `POST /api/posts/comments` - adds a comment
+ `GET /api/posts/comments/:id` - retrieves a specific comment
+ `DELETE /api/posts/comments/:id` - deletes a comment

### `likes`
+ `POST /api/posts/comments/likes` - likes a post
+ `DELETE /api/posts/comments/likes` - unlikes a post

### `follows`
+ `POST /api/users/follows/:id ` - follows a user
+ `DELETE /api/users/follows/:id` - unfollows a user