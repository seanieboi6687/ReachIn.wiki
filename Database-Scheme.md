# Users
| column_name     | data_type | details                   |
|-----------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```email```           | string    | not null, indexed, unique |
| ```phone_number```    | string    | not null                  |
| ```first_name```      | string    | not null                  |
| ```last_name```       | string    | not null                  |
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null, indexed, unique |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |
* has_many: posts
* has_many: comments
* has_many: likes
* has_many: connections
# Posts
| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, primary key          |
| ```author_id```   | integer   | not null, indexed, foreign key |
| ```body```        | text      | not null                       |
| ```created_at```  | datetime  | not null                       |
| ```updated_at```  | datetime  | not null                       |
* foreign_key: author_id (users table)
* belongs_to: author
* has_many: comments
* has_many: likes
# Comments
| column_name | data_type | details                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, primary key          |
| ```author_id```   | integer   | not null, indexed, foreign key |
| ```post_id```     | integer   | not null, indexed, foreign key |
| ```body```        | text      | not null                       |
| ```created_at```  | datetime  | not null                       |
| ```updated_at```  | datetime  | not null                       |
* foreign_key: author_id (users table)
* belongs_to: author
* belongs_to: post
* has_many: likes
# Connections
| column_name   | data_type | details                        |
|---------------|-----------|--------------------------------|
| ```id```            | integer   | not null, primary key          |
| ```user_id```       | integer   | not null, indexed, foreign key |
| ```connection_id``` | integer   | not null, indexed, foreign key |
| ```created_at```    | datetime  | not null                       |
| ```updated_at```    | datetime  | not null                       |
* foreign_key: user_id (users table)
* foreign_key: connection_id (whom the user is connected with)
* belongs_to: user
* belongs_to: connection
# Likes
| column_name | data_type | details               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```liker_id```    | integer   | not null, foreign key |
| ```like_type```   | string    | not null, indexed     |
| ```created_at```  | datetime  | not null              |
| ```updated_at```  | datetime  | not null              |
* foreign_key: liker_id (users table)
* belongs_to: liker
