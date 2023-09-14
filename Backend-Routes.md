# HTML
* ```GET /``` - ```StaticPagesController#Frontendindex```
# API Endpoints
# ```sessions```
* ```POST /api/session``` - Sign In
* ```DELETE /api/session``` - Sign Out
# ```users```
* ```GET /api/users``` - GET all users
* ```GET /api/users/:id``` - GET a single user
* ```POST /api/users``` - CREATE a user
* ```PATCH /api/users/:d``` - EDIT a user
# ```posts```
* ```GET /api/posts``` - GET all posts
* ```GET /api/posts/:id``` - GET a single post
* ```POST /api/posts``` - CREATE a post
* ```PATCH /api/posts/:id``` - UPDATE a post
* ```DELETE /api/posts/:id``` - DELETE a post
# ```comments```
* ```GET /api/comments/:id``` - GET a single comment
* ```POST /api/comments``` - CREATE a comment
* ```PATCH /api/comments/:id``` - UPDATE a comment
* ```DELETE /api/comments/:id``` - DELETE a comment
# ```connections```
* ```GET /api/users/:id/connections``` - GET all connections for the user
* ```GET /api/connections/:id``` - GET a single connection
* ```POST /api/connections/new``` - CREATE a connection
* ```DELETE /api/connections/:id``` - DELETE a connection
# ```likes```
* ```POST /api/likes/new``` CREATE a like
* ```DELETE /api/likes/:id``` DELETE a like