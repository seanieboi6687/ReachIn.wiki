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
