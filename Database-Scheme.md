# Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| phone number    | string    | not null                  |
| first name      | string    | not null                  |
| last name       | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |
* has_many: posts
* has_many: jobposts
* has_many: comments
* has_many: likes
* has_many: connections
# Posts
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* belongs_to: author
* has_many: comments
* has_many: likes
# Job Posts
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| id           | integer   | not null, primary key          |
| owner_id     | integer   | not null, indexed, foreign key |
| title        | text      | not null                       |
| description  | text      | not null                       |
| location     | text      | not null                       |
| salary       | text      | not null                       |
| company_name | text      | not null                       |
| company_info | text      | not null                       |
| created_at   | datetime  | not null                       |
| updated_at   | datetime  | not null                       |
* belongs_to: owner
# Comments
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| author_id   | integer   | not null, indexed, foreign key |
| post_id     | integer   | not null, indexed, foreign key |
| body        | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
* belongs_to: author
* belongs_to: post
* has_many: likes
# Connection
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, indexed, foreign key |
| connection_id | integer   | not null, indexed, foreign key |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |
* belongs_to: user
* belongs_to: connection
# Likes
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| liker_id    | integer   | not null, foreign key |
| like_type   | string    | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
* belongs_to: liker
