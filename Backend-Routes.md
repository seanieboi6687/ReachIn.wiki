# ```sessions```
* ```POST /api/session``` - Sign In
* ```DELETE /api/session``` - Sign Out
# ```users```
* ```GET /api/users``` - GET all users
* ```GET /api/users/:user_id``` - GET a single user
* ```POST /api/users``` - CREATE a user
* ```PATCH /api/users/:user_id``` - EDIT a user
# ```posts```
* ```GET /api/posts``` - GET all posts
* ```GET /api/posts/:post_id``` - GET a single post
* ```POST /api/posts``` - CREATE a post
* ```PATCH /api/posts/:post_id``` - UPDATE a post
* ```DELETE /api/posts/:post_id``` - DELETE a post
# ```comments```
* ```GET /api/comments``` - GET all comments
* ```GET /api/comments/:comment_id``` - GET a single comment
* ```POST /api/comments``` - CREATE a comment
* ```PATCH /api/comments/:comment_id``` - UPDATE a comment
* ```DELETE /api/comments/:comment_id``` - DELETE a comment
# ```connections```
* ```GET /api/connections``` - GET all connections
* ```GET /api/connections/:connection_id``` - GET a single connection
* ```POST /api/connections/new``` - CREATE a connection
* ```DELETE /api/connections/:connection_id``` - DELETE a connection
# ```likes```
* ```GET /api/likes``` GET all likes
* ```POST /api/likes/new``` CREATE a like
* ```DELETE /api/likes/:like_id``` DELETE a like