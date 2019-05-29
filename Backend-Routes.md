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
+ `POST /api/posts/:id/comments` - adds a comment
+ `GET /api/posts/:id/comments/:id` - retrieves a specific comment
+ `DELETE /api/posts/"id/comments/:id` - deletes a comment

### `likes`
+ `POST /api/likes` - likes a post or comment
+ `DELETE /api/likes` - unlikes a post or comment

### `follows`
+ `POST /api/users/:id/follows/:id ` - follows a user
+ `DELETE /api/users/:id/follows/:id` - unfollows a user