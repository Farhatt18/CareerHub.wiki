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
| user_id         | bigint     | not null, indexed, foreign_key |
| created_at      | datetime   | not null                       |
| updated_at      | datetime   | not null                       |

+ `user_id` references `users`
+ index on `user_id`
+ `belongs_to: author`


