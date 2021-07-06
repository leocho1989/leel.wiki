# leel Postgres Database Schema

## Users(leelers)

***

|  **column name**   | data type  | details |
|  :----  | :----  | :----  |
| `id`  | integer | not null, primary key |
| `username`  | string | not null, indexed, unique |
| `email`  | string | not null, indexed, unique  |
| `password_digest`  | string | not null |
| `session_token`  | string | not null, indexed, unique |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
* index on `username, unique:true`
* index on `email, unique:true`
* index on `session_token, unique:true`

* leelers has many leel_posts
* leelers has many likes

## leel_posts

***

|  **column name**   | data type  | details |
|  :----  | :----  | :----  |
| `id`  | integer | not null, primary key |
| `body`  | string | not null |
| `author_id`  | integer | not null, indexed, foreign key  |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
* `author_id` references `users(leelers)`
* index on `author_id`

* leel_posts has many likes
* leel_posts belongs to a leeler

## Likes

***

|  **column name**   | data type  | details |
|  :----  | :----  | :----  |
| `id`  | integer | not null, primary key |
| `user_id`  | integer | not null, indexed, foreign key |
| `leel_id`  | integer | not null, indexed, foreign key  |
| `created_at`  | datetime | not null |
| `updated_at`  | datetime | not null |
* `user_id` references `users(leelers)`
* `leel_id` references `leels`
* index on `user_id, unique:true`
* index on `leel_id, unique:true`

* like belongs to a leeler
* like belongs to a leel_post
