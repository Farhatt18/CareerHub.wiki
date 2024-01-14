# Postgres Database Schema

## ***`Users Table`***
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

## ***`Posts Table`***
| column name | data type  | details                        |
|-------------|------------|--------------------------------|
| id          | bigint     | not null, primary key          |
| author_id   | bigint     | not null, foreign_key          |
| content     | text       |                                |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |

+ `author_id` references `users`
+ `belongs_to: user`

| column name | data type  | details                        |
|-------------|------------|--------------------------------|
| id          | bigint     | not null, primary key          |
| user_id     | bigint     | not null, indexed, foreign_key |
| post_id     | bigint     | not null, indexed, foreign_key |
| body        | text       |                                |
| created_at  | datetime   | not null                       |
| updated_at  | datetime   | not null                       |
+ `user_id` references `users`
+ `post_id` references `posts`
+ index on `user_id, unique: true`
+ index on `post_id, unique: true`
+ `belongs_to: user`
+ `belongs_to: post`

## ***`Likes Table`***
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

## Connections Table

| Column Name         | Data Type  | Details                                     |
|----------------------|------------|---------------------------------------------|
| id                   | BIGINT     | not null, Primary Key                       |
| user_id_1            | BIGINT     |                                             |
| user_id_2            | BIGINT     |                                             |
| status               | VARCHAR(50)| Default 'pending'                           |
| created_at           | datatime | Not null                                    |

+ `user_id_1` references `user_1`
+ `user_id_2` references `user_2`


## ***`Profile Table`***
| Column Name         | Data Type  | Details                                     |
|----------------------|------------|---------------------------------------------|
| id                   | BIGINT     | not null, Primary Key                       |
| user_id              | BIGINT     | not null, foreign key                       |
| first_name           | VARCHAR(50)|                                             |
| last_name            | VARCHAR(50)|                                             |
| profile_picture_url  | VARCHAR(255)|                                            |
| bio                  | TEXT       |                                             |
| skills               | TEXT       |                                             |
| education            | TEXT       |                                             |
| work_experience      | TEXT       |                                             |
| achievements         | TEXT       |                                             |
| privacy_settings     | TEXT       |                                             |
| created_at           | datetime   | not null                                    |
| updated_at           | datetime   | not null                                    |

+ `user_id` references `users`
+ `belongs_to: users`




