# Postgres Database Schema

## ***`Users`***
| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| id              | bigint     | not null, primary key     |
| username        | string     | not null, indexed, unique |
| email           | string     | not null, indexed, unique |
| password_digest | string     | not null                  |
| session_token   | string     | not null, indexed, unique |
| created_at      | datetime   | not null                  |
| updated_at      | datetime   | not null                  |

+  index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has-many : posts`
+ `has-many : likes`

## ***`Profile`***
| column name     | data type  | details                        |
|-----------------|------------|--------------------------------|
| id              | bigint     | not null, primary key          |
| name            | string     |                                |
| skills          | text       |                                |
| education       | text       |                                |
| work_experience | text       |                                |
| achievements    | text       |                                |
| user_id         | bigint     | not null, foreign_key          |
| created_at      | datetime   | not null                       |
| updated_at      | datetime   | not null                       |

+ `user_id` references `users`
+ `belongs_to: user`

## ***`Posts`***
| column name | data type  | details                        |
|-------------|------------|--------------------------------|
| id          | bigint     | not null, primary key          |
| author_id   | bigint     | not null, foreign_key          |
| content     | text       |                                |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

+ `author_id` references `users`
+ `belongs_to: user`

## ***`Likes`***
| column name | data type  | details                        |
|-------------|------------|--------------------------------|
| id          | bigint     | not null, primary key          |
| user_id     | bigint     | not null, indexed, foreign_key |
| post_id     | bigint     | not null, indexed, foreign_key |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |
+ `user_id` references `users`
+ `post_id` references `posts`
+ index on `user_id, unique: true`
+ index on `post_id, unique: true`
+ `belongs_to: user`
+ `belongs_to: post`



