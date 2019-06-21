Welcome to the InstaDjour wiki!

# **Database Schema**

***

## users

|column name	| data type	| details
| ------------- | ------------- | ---------
|`id`	        |  integer	| not null, primary key
|`username`	|  string	| not null, indexed, unique
|`email`	|  string	| indexed, unique
|`full_name`    |  string       | indexed
|`password_digest`|  string	| not null
|`session_token`	|  string	| not null, indexed, unique
|`created_at`	|  datetime	| not null
|`updated_at`	|  datetime	| not null 

* `user` `has many posts`
* `user` `has many follows`
* `user` `has many followers through follows`
* `user` `has many comments`
* `user` `has many likes`
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
***



## posts
|column name|data type	|details
| ------------- | ------------- | ---------
|`id`	|integer	|not null, primary key
|`user_id`	|integer	|not null, foreign key, indexed
|`caption`	|text	
|`created_at`	|string	|not null
|`updated_at`	|string	|not null

* `user_id` `references users` 
* `post` `belongs to a user`
* `post` `has many likes`
* `post` `has many comments`
* index on `user_id`
***


## comments
|column name	|data type	|details
| ------------- | ------------- | ---------
|`id`	|integer	|not null, primary key
|`user_id`	|integer	|not null, foreign key, indexed
|`post_id`	|integer	|not null, foreign key, indexed
|`body`	|text	
|`created_at`	|string	|not null
|`updated_at`	|string	|not null

* `user_id` `references users`
* `post_id` `references post`
* `comment` `belongs to a user`
* `comment` `belongs to a post`
* `comment` `has many likes`
* index on `user_id`
* index on `post_id`
***


## likes
|column name	|data type	|details
| ------------- | ------------- | ---------
|`id`	|integer	||not null, primary key
|`user_id`	|integer |not null, foreign key, indexed
|`comment_id`	|integer |not null, foreign key, indexed
|`post_id`	|integer|	not null, foreign key, indexed
|`created_at`	|string	|not null
|`updated_at`	|string|not null
|`likeable_type`| string?| not null(maybe)
|`likeable_id`| integer| not null, 

* `user_id` `references users`
* `post_id` `references posts`
* `like` `belongs to a user`
* `like` `belongs to a post`
* `like` `belongs to a comment`
* index on `[:user_id, :likeable_type, :likeable_id], unique: true`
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