Welcome to the InstaDjour wiki!

# **Database Schema**

***

## users

|column name	| data type	| details
| ------------- | ------------- | ---------
|`id`	        |  integer	| not null, primary key
|`username`	|  string	| not null, indexed, unique
|`email`	        |  string	| not null, indexed, unique
|`password_digest`|  string	| not null
|`session_token`	|  string	| not null, indexed, unique
|`created_at`	|  datetime	| not null
|`updated_at`	|  datetime	| not null 

* `user` `has many photos`
* `user` `has many follows`
* `user` `has many followers through follows`
* `user` `has many comments`
* `user` `has many likes`
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
***



## photos
|column name|data type	|details
| ------------- | ------------- | ---------
|`id`	|integer	|not null, primary key
|`user_id`	|integer	|not null, foreign key, indexed
|`caption`	|text	
|`photo_url`	|string	
|`created_at`	|string	|not null
|`updated_at`	|string	|not null

* `user_id` `references users` 
* `photo` `belongs to a user`
* `photo` `has many likes`
* `photo` `has many comments`
* index on `user_id`
***


## likes
|column name	|data type	|details
| ------------- | ------------- | ---------
|`id`	|integer	||not null, primary key
|`user_id`	|integer |not null, foreign key, indexed
|`comment_id`	|integer |not null, foreign key, indexed
|`photo_id`	|integer|	not null, foreign key, indexed
|`created_at`	|string	|not null
|`updated_at`	|string|not null

* `user_id` `references users`
* `photo_id` `references photos`
* `like` `belongs to a user`
* `like` `belongs to a photo`
* `like` `belongs to a comment`
* index on `[:photo_id, :user_id], unique: true`
***


## comments
|column name	|data type	|details
| ------------- | ------------- | ---------
|`id`	|integer	|not null, primary key
|`user_id`	|integer	|not null, foreign key, indexed
|`photo_id`	|integer	|not null, foreign key, indexed
|`body`	|text	
|`created_at`	|string	|not null
|`updated_at`	|string	|not null

* `user_id` `references users`
* `photo_id` `references photos`
* `comment` `belongs to a user`
* `comment` `belongs to a photo`
* `comment` `has many likes`
* index on `user_id`
* index on `photo_id`
***


## follows
|column name|	data type|	details
| ------------- | ------------- | ---------
|`id`	|integer	|not null, primary key
|`follower_id`	|integer	|not null, foreign key, indexed
|`following_id`	|integer	|not null, foreign key, indexed
|`created_at`	|string	|not null
|`updated_at`	|string	|not null

* `follower_id` `references users (current user)` 
* `following_id` `references users (user being followed)` 
* `follow` `belongs to a follower`
* `follow` `belongs to a followed-user`
* index on `[:following_id, :user_id], unique: true`
***