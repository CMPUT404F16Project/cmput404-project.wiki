GET /posts/
- return list of all public posts

GET /posts/<postID>
- return single post

GET posts/<postID>/comments?page=4&size=40
- return comments of specific post
- supports paging and size

DELETE posts/<postID>
- delete specific post

POST /posts/
- send post data

PUT /posts/
- editing


POST /author/
- create user

PUT /author/
- edit details and stuff

GET /author/posts?page=4&size=50
- return posts for page 4 given size 50

GET /author/<authorID>
- returns specific author profile

GET /friends/<AuthorID>
- return friends for specific author

GET /friends/<authorid1>/<authorid2>
- return true if both authors are friends

POST /friends/<AuthorID>
- send list of people who you think are friends
- return a list of people who are actually friends

POST /friendrequest
- send yourself and potential friend
- return ok
- see examples

POST /login
- send token stuff






