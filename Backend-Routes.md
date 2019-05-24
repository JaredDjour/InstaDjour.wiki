# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns all users information
+ `GET /api/users/:id` - returns a user information
+ `POST /api/users` - signs up a user
+ `PATCH /api/users` - edits a user information

### `session`
+ `POST /api/session` - login
+ `DELETE /api/session` - logout

### `photos`
+ `GET /api/photos` -  users' photos user is following
+ `GET /api/users/:id/photos` - user's photo index
+ `GET /api/photos/:id` - shows photo
+ `POST /api/photos/ ` - posts new photo
+ `PATCH /api/photos/:id` - edits a photo
+ `DELETE /api/photos/:id` - deletes a photo

### `likes`
+ `POST /api/likes/:id` - like a photo
+ `DELETE /api/likes/:id` - unlikes a photo

### `comments`
+ `POST /api/comments/:id ` - creates a comment
+ `DELETE /api/comments/:id` - deletes a comment

### `follows`
+ `POST /api/follows/:id ` - follows a user
+ `DELETE /api/follows/:id` - unfollows a user