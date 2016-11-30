**Table of Contents** 
- **[Posts API](#posts-api)**
  - GET /posts/
  - GET /posts/<postID>
  - GET /posts/\<postID\>/comments?page=4&size=40
  - POST /posts/\<postID\>/comments/ **(NEW)**
  - DELETE /posts/
  - POST /posts/
  - PUT /posts/<postID>
- **[Author API](#author-api)**
  - POST /author/
  - PUT /author/<authorID>
  - GET /author/posts?page=1&size=2
  - GET /author/
- **[Friends API](#friends-api)**
  - GET /friends/\<AuthorID\>
  - GET /friends/\<authorid1\>/\<authorid2\>
  - POST /friends/\<AuthorID\>
  - POST /friendrequest
- **[Authorization API](#authorization-api)**
  - POST /login
- **[Comments API](#comments-api)**
 - GET /posts/postID/comments
 - POST /posts/postID/comments

# Posts API
####GET /posts/
- return list of all public posts

<details>
  <summary>Example Response (Click to expand -- not work on FF version < 49)</summary>
  <p>
```json
{
{
    "count": 6,
    "posts": [
        {
            "id": "73f9845b-e70d-46c9-9f31-1d41b2f4bdd7",
            "title": "sadfsafd",
            "source": "http://192.168.33.10:8000/posts/?size=12",
            "origin": "http://192.168.33.10:8000/posts/73f9845b-e70d-46c9-9f31-1d41b2f4bdd7",
            "description": "asdfsdfsadf",
            "content": "w3er234",
            "category": "gbfd",
            "author": {
                "id": "312cb428-1589-4068-9aeb-a5561731afa1",
                "displayName": "kt",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": "asdfsadf",
                "host": "http://127.0.0.1:8000",
                "github": "",
                "url": "http://127.0.0.1:8000"
            },
            "visibility": "PUBLIC",
            "published": "2016-11-27T20:18:49.100022Z",
            "contentType": "text/plain",
            "comments": [
                {
                    "id": "e08def1a-35e3-443f-acd5-40451774bacd",
                    "guid": "e08def1a-35e3-443f-acd5-40451774bacd",
                    "comment": "lfskjfaslkdjflsakdjflsakdfjlaskdfj",
                    "author": {
                        "id": "db34ca31-8f4d-48d7-a769-62550dc74ae2",
                        "displayName": "admin",
                        "first_name": "",
                        "last_name": "",
                        "email": "",
                        "bio": "fsdsadfsfd",
                        "host": "http://127.0.0.1:8000",
                        "github": "",
                        "url": "http://127.0.0.1:8000"
                    },
                    "pubDate": "2016-11-28T21:15:33.274074Z",
                    "published": "2016-11-28T21:15:33.274074Z",
                    "post": "73f9845b-e70d-46c9-9f31-1d41b2f4bdd7",
                    "contentType": "text/markdown",
                    "foreign_post": null
                },
                {
                    "id": "0632720f-584d-46d9-b67d-7723a60b57e0",
                    "guid": "0632720f-584d-46d9-b67d-7723a60b57e0",
                    "comment": "lfskjfaslkdjflsakdjflsakdfjlaskdfj",
                    "author": {
                        "id": "db34ca31-8f4d-48d7-a769-62550dc74ae2",
                        "displayName": "admin",
                        "first_name": "",
                        "last_name": "",
                        "email": "",
                        "bio": "fsdsadfsfd",
                        "host": "http://127.0.0.1:8000",
                        "github": "",
                        "url": "http://127.0.0.1:8000"
                    },
                    "pubDate": "2016-11-28T21:17:54.175342Z",
                    "published": "2016-11-28T21:17:54.175342Z",
                    "post": "73f9845b-e70d-46c9-9f31-1d41b2f4bdd7",
                    "contentType": "text/markdown",
                    "foreign_post": null
                },
                {
                    "id": "a8ef90e2-6b23-4222-a610-59e7afeb1de8",
                    "guid": "a8ef90e2-6b23-4222-a610-59e7afeb1de8",
                    "comment": "lfskjfaslkdjflsakdjflsakdfjlaskdfj",
                    "author": {
                        "id": "db34ca31-8f4d-48d7-a769-62550dc74ae2",
                        "displayName": "admin",
                        "first_name": "",
                        "last_name": "",
                        "email": "",
                        "bio": "fsdsadfsfd",
                        "host": "http://127.0.0.1:8000",
                        "github": "",
                        "url": "http://127.0.0.1:8000"
                    },
                    "pubDate": "2016-11-28T21:21:33.071726Z",
                    "published": "2016-11-28T21:21:33.071726Z",
                    "post": "73f9845b-e70d-46c9-9f31-1d41b2f4bdd7",
                    "contentType": "text/markdown",
                    "foreign_post": null
                },
                {
                    "id": "edca18fa-0212-4021-b166-8e7a68020f1a",
                    "guid": "edca18fa-0212-4021-b166-8e7a68020f1a",
                    "comment": "lfskjfaslkdjflsakdjflsakdfjlaskdfj",
                    "author": {
                        "id": "db34ca31-8f4d-48d7-a769-62550dc74ae2",
                        "displayName": "admin",
                        "first_name": "",
                        "last_name": "",
                        "email": "",
                        "bio": "fsdsadfsfd",
                        "host": "http://127.0.0.1:8000",
                        "github": "",
                        "url": "http://127.0.0.1:8000"
                    },
                    "pubDate": "2016-11-28T21:22:20.484595Z",
                    "published": "2016-11-28T21:22:20.484595Z",
                    "post": "73f9845b-e70d-46c9-9f31-1d41b2f4bdd7",
                    "contentType": "text/markdown",
                    "foreign_post": null
                },
                {
                    "id": "954d81c6-da43-4f0a-95ef-c9079f04b704",
                    "guid": "954d81c6-da43-4f0a-95ef-c9079f04b704",
                    "comment": "new post with new shit",
                    "author": {
                        "id": "db34ca31-8f4d-48d7-a769-62550dc74ae2",
                        "displayName": "admin",
                        "first_name": "",
                        "last_name": "",
                        "email": "",
                        "bio": "fsdsadfsfd",
                        "host": "http://127.0.0.1:8000",
                        "github": "",
                        "url": "http://127.0.0.1:8000"
                    },
                    "pubDate": "2016-11-29T09:25:14.767498Z",
                    "published": "2016-11-29T09:25:14.767498Z",
                    "post": "73f9845b-e70d-46c9-9f31-1d41b2f4bdd7",
                    "contentType": "text/markdown",
                    "foreign_post": null
                }
            ]
        },
        {
            "id": "c064f1a1-e7d7-4c5c-9f95-a56c62096f01",
            "title": "sadfsafd",
            "source": "http://192.168.33.10:8000/posts/?size=12",
            "origin": "http://192.168.33.10:8000/posts/c064f1a1-e7d7-4c5c-9f95-a56c62096f01",
            "description": "asdfsdfsadf",
            "content": "w3er234",
            "category": "gbfd",
            "author": {
                "id": "312cb428-1589-4068-9aeb-a5561731afa1",
                "displayName": "kt",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": "asdfsadf",
                "host": "http://127.0.0.1:8000",
                "github": "",
                "url": "http://127.0.0.1:8000"
            },
            "visibility": "PUBLIC",
            "published": "2016-11-27T20:18:52.032556Z",
            "contentType": "text/plain",
            "comments": []
        },
        {
            "id": "160e09e3-4794-4ede-9ae8-79d118163861",
            "title": "sadfsafd",
            "source": "http://192.168.33.10:8000/posts/?size=12",
            "origin": "http://192.168.33.10:8000/posts/160e09e3-4794-4ede-9ae8-79d118163861",
            "description": "asdfsdfsadf",
            "content": "w3er234",
            "category": "gbfd",
            "author": {
                "id": "312cb428-1589-4068-9aeb-a5561731afa1",
                "displayName": "kt",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": "asdfsadf",
                "host": "http://127.0.0.1:8000",
                "github": "",
                "url": "http://127.0.0.1:8000"
            },
            "visibility": "PUBLIC",
            "published": "2016-11-27T20:18:53.700228Z",
            "contentType": "text/plain",
            "comments": [
                {
                    "id": "a4ad0b28-13b1-45e9-b7bb-392d766b50d0",
                    "guid": "a4ad0b28-13b1-45e9-b7bb-392d766b50d0",
                    "comment": "Posting to Remote post from remote",
                    "author": {
                        "id": "f85493c3-f1bf-4d7e-99c2-ed4e099dc9c1",
                        "displayName": "http://cmput404f16t04dev.herokuapp.com/api/author/f85493c3-f1bf-4d7e-99c2-ed4e099dc9c1/__walnuts",
                        "first_name": "",
                        "last_name": "",
                        "email": "",
                        "bio": null,
                        "host": "http://cmput404f16t04dev.herokuapp.com/api",
                        "github": null,
                        "url": "http://cmput404f16t04dev.herokuapp.com/api/author/f85493c3-f1bf-4d7e-99c2-ed4e099dc9c1/"
                    },
                    "pubDate": "2016-11-29T09:29:25.079637Z",
                    "published": "2016-11-29T09:29:25.079637Z",
                    "post": "160e09e3-4794-4ede-9ae8-79d118163861",
                    "contentType": "text/markdown",
                    "foreign_post": null
                }
            ]
        },
        {
            "id": "515dbb29-63d0-4236-b3a7-63a00b27b149",
            "title": "asdfsadf",
            "source": "http://192.168.33.10:8000/posts",
            "origin": "http://192.168.33.10:8000/posts515dbb29-63d0-4236-b3a7-63a00b27b149",
            "description": "asdfasdf",
            "content": "asdfasdf",
            "category": "asdfsadf",
            "author": {
                "id": "312cb428-1589-4068-9aeb-a5561731afa1",
                "displayName": "kt",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": "asdfsadf",
                "host": "http://127.0.0.1:8000",
                "github": "",
                "url": "http://127.0.0.1:8000"
            },
            "visibility": "PUBLIC",
            "published": "2016-11-30T06:48:06.068433Z",
            "contentType": "text/plain",
            "comments": []
        },
        {
            "id": "7748aac9-1e6b-4682-aa8e-8c0017ea7d37",
            "title": "asdfsadf",
            "source": "http://192.168.33.10:8000/posts",
            "origin": "http://192.168.33.10:8000/posts/7748aac9-1e6b-4682-aa8e-8c0017ea7d37",
            "description": "asdfasdf",
            "content": "asdfasdf",
            "category": "asdfsadf",
            "author": {
                "id": "312cb428-1589-4068-9aeb-a5561731afa1",
                "displayName": "kt",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": "asdfsadf",
                "host": "http://127.0.0.1:8000",
                "github": "",
                "url": "http://127.0.0.1:8000"
            },
            "visibility": "PUBLIC",
            "published": "2016-11-30T06:48:19.684885Z",
            "contentType": "text/plain",
            "comments": []
        },
        {
            "id": "bc98fa37-0c56-413f-9451-8ce35c8b1b34",
            "title": "asdfsadf",
            "source": "http://192.168.33.10:8000/posts/",
            "origin": "http://192.168.33.10:8000/posts/bc98fa37-0c56-413f-9451-8ce35c8b1b34",
            "description": "asdfasdf",
            "content": "asdfasdf",
            "category": "asdfsadf",
            "author": {
                "id": "312cb428-1589-4068-9aeb-a5561731afa1",
                "displayName": "kt",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": "asdfsadf",
                "host": "http://127.0.0.1:8000",
                "github": "",
                "url": "http://127.0.0.1:8000"
            },
            "visibility": "PUBLIC",
            "published": "2016-11-30T06:48:24.259877Z",
            "contentType": "text/plain",
            "comments": []
        }
    ],
    "next": null,
    "query": "posts",
    "size": 20,
    "previous": null
}
```
  </p>
</details>

----

####GET /posts/\<postID\>
- return single post

<details>
  <summary>Example Response (Click to expand -- not work on FF version < 49)</summary>
  <p>
```json
{
    "count": 1,
    "posts": {
        "id": "bc98fa37-0c56-413f-9451-8ce35c8b1b34",
        "title": "asdfsadf",
        "source": "http://192.168.33.10:8000/posts/",
        "origin": "http://192.168.33.10:8000/posts/bc98fa37-0c56-413f-9451-8ce35c8b1b34",
        "description": "asdfasdf",
        "content": "asdfasdf",
        "category": "asdfsadf",
        "author": {
            "id": "312cb428-1589-4068-9aeb-a5561731afa1",
            "displayName": "kt",
            "first_name": "",
            "last_name": "",
            "email": "",
            "bio": "asdfsadf",
            "host": "http://127.0.0.1:8000",
            "github": "",
            "url": "http://127.0.0.1:8000"
        },
        "visibility": "PUBLIC",
        "published": "2016-11-30T06:48:24.259877Z",
        "contentType": "text/plain",
        "comments": []
    },
    "size": 10
}
```
  </p>
</details>


----

####GET /posts/\<postID\>/comments?page=4&size=40
- return comments of specific post 
- supports paging and size
- **Basic Auth** is required 

<details>
  <summary>Example Request</summary>
  <p>
```html
GET /posts/?page=1&size=3 HTTP/1.1

Authorization: Basic MTp0ZXN0MTIz
```
  </p>
 </details>

<details>
  <summary>Example Response</summary>
  <p>
```json
{
    "count": 18,
    "posts": [
        {
            "id": "f460d8c3-146b-4345-a445-feed98b0ac82",
            "title": "213123123 -- updated again",
            "source": "http://localhost:8000/",
            "origin": "http://localhost:8000/posts/f460d8c3-146b-4345-a445-feed98b0ac82",
            "description": "1",
            "content": "12312321",
            "category": "1",
            "author": {
                "id": "7ac13bbe-80c4-4956-b1ab-fdc2f715cf82",
                "displayName": "1",
                "first_name": "Alice",
                "last_name": "WU",
                "email": "alice@Gmail.com",
                "bio": "whxaxes",
                "host": "http://localhost:8000/",
                "github_username": "ulicenix"
            },
            "visibility": "PUBLIC",
            "publish_time": "2016-11-05T00:46:26.789607Z",
            "content_type": "text/plain",
            "comments": []
        },
        {
            "id": "4f9bb155-74ed-416d-8098-83d126cd8fdb",
            "title": "123213",
            "source": "http://localhost:8000/",
            "origin": "http://localhost:8000/posts/4f9bb155-74ed-416d-8098-83d126cd8fdb",
            "description": "123213",
            "content": "123213",
            "category": "123213",
            "author": {
                "id": "7ac13bbe-80c4-4956-b1ab-fdc2f715cf82",
                "displayName": "1",
                "first_name": "Alice",
                "last_name": "WU",
                "email": "alice@Gmail.com",
                "bio": "whxaxes",
                "host": "http://localhost:8000/",
                "github_username": "ulicenix"
            },
            "visibility": "PUBLIC",
            "publish_time": "2016-11-04T06:21:24.386838Z",
            "content_type": "text/markdown",
            "comments": []
        },
        {
            "id": "62f71360-9888-4dfa-851d-bb6386cdcaf5",
            "title": "12323123213",
            "source": "http://localhost:8000/",
            "origin": "http://localhost:8000/posts/62f71360-9888-4dfa-851d-bb6386cdcaf5",
            "description": "123213",
            "content": "123213213",
            "category": "123213",
            "author": {
                "id": "7ac13bbe-80c4-4956-b1ab-fdc2f715cf82",
                "displayName": "1",
                "first_name": "Alice",
                "last_name": "WU",
                "email": "alice@Gmail.com",
                "bio": "whxaxes",
                "host": "http://localhost:8000/",
                "github_username": "ulicenix"
            },
            "visibility": "PUBLIC",
            "publish_time": "2016-11-04T06:22:44.067883Z",
            "content_type": "text/markdown",
            "comments": []
        }
    ],
    "next": "http://localhost:8000/posts/?page=2&size=3",
    "query": "posts",
    "size": 10,
    "previous": null
}
```
  </p>
</details>

----
####POST /posts/\<postID\>/comments/
- Post comments of a specific post
- **Basic Auth** is required 

<details>
  <summary>Example Request</summary>
  <p>
```json
{
    query: "addComment",
    comment: {
        author: {
            id: "i34w-eqwe-213d-erwer",
            displayName: "Don Joe",
            host: "http://noneofyourbeeswax.heroku.com/api/"
        },
        comment: "Boom! Phrasing!",
        contentType: "text/markdown"
    }    
}

```
  </p>
 </details>
----

####DELETE /posts/<postID>
- delete specific post
- **Basic Auth** is required

<details>
  <summary>Example Request for DELELTE /posts/<\postID\></summary>
  <p>
```html
DELETE /posts/f460d8c3-146b-4345-a445-feed98b0ac82/ HTTP/1.1
Authorization: Basic MTp0ZXN0MTIz
```
  </p>
</details>
----

####POST /posts/
- send post data
- **Basic Auth** is required in the header (￣(エ)￣)ゞ

<details>
  <summary>Example Request for POST /posts/</summary>
  <p>
```json
// HEADERS: 

POST /posts/ HTTP/1.1

Authorization: Basic MTp0ZXN0MTIz 

{
    "title": "Title",  // maxLength === 50
    "source": "http://localhost:5000", // where your server is
    "description": "brief description of post content", // maxLength === 50
    "content": "content", // Required
    "category": "BS"  // maxLength === 50, string, not a list
    "visibility": "PUBLIC" // ["PUBLIC", "PRIVATE", "SERVERONLY", "FRIENDS", "FOAF"]
    "content_type": "text/plain" // or "text/markdown"
}
```
  </p>
</details>

----

####PUT /posts/\<postID\>
- updating a specific post
- **Basic Auth** is required

<details>
  <summary>Example Request for POST /posts/\<postID\></summary>
  <p>
```json
// HEADERS: 

PUT /posts/6f6959ab-96dc-4c7d-8169-3ae6cc090513 HTTP/1.1

Authorization: Basic MTp0ZXN0MTIz // 

{
    "title": "Title -- update",  // maxLength === 50
    "source": "http://localhost:5000", // where your server is
    "description": "brief description of post content", // maxLength === 50
    "content": "content", // Required
    "category": "BS"  // maxLength === 50, string, not a list
    "visibility": "PUBLIC" // ["PUBLIC", "PRIVATE", "SERVERONLY", "FRIENDS", "FOAF"]
    "content_type": "text/markdown" // or "text/plain"
}
```
  </p>
</details>


----
# Author API

####POST /author/
- create user

<details>
  <summary>Example Request</summary>
  <p>
```json
POST /author/ HTTP/1.1

{
  displayName: "Alice", //**required**
  password: "test123" //**required**
  first_name: "",
  last_name: "",
  email: "",
  bio: "",
  host: "http://localhost:8080" //**required**
  github_username: "ulicenix"
}
```
  </p>
</details>

----

####PUT /author/\<authorID\>
- edit author profile

<details>
  <summary>Example Request</summary>
  <p>
```json
PUT /author/7ac13bbe-80c4-4956-b1ab-fdc2f715cf82/ HTTP/1.1

{
  displayName: "Alice", //**required**
  password: "test123" //**required**
  first_name: "",
  last_name: "",
  email: "",
  bio: "Updated bio -- haha",
  host: "http://localhost:8080" //**required**
  github_username: "ulicenix"
}
```
  </p>
</details>
----

####GET /author/posts?page=1&size=2
- return posts that are visible to the currently authenticated author on page 1 given size 2
- **Basic Auth** is required

<details>
  <summary>Example Request Header</summary>
  <p>
```json
GET /author/posts/?page=1&size=2 HTTP/1.1
Authorization: Basic MTp0ZXN0MTIz

```
  </p>
</details>

<details>
  <summary>Example Response</summary>
  <p>
```json
{
    "count": 37,
    "posts": [
        {
            "id": "a4d287fd-568f-40a1-97b3-abf243bee044",
            "title": "Edited by me and private t ome (markdown)",
            "source": "http://localhost:8000/",
            "origin": "http://localhost:8000/posts/a4d287fd-568f-40a1-97b3-abf243bee044",
            "description": "new",
            "content": "nothing new to me, is markdown now",
            "category": "nothing",
            "author": {
                "id": "7ac13bbe-80c4-4956-b1ab-fdc2f715cf82",
                "displayName": "1",
                "first_name": "Alice",
                "last_name": "WU",
                "email": "alice@Gmail.com",
                "bio": "whxaxes",
                "host": "http://localhost:8000/",
                "github_username": "heykevin"
            },
            "visibility": "PRIVATE",
            "publish_time": "2016-11-04T15:41:16.971392Z",
            "content_type": "text/plain",
            "comments": []
        },
        {
            "id": "13ee5777-87a0-484b-8d7c-6dbaf9f9f027",
            "title": "Markdown Again",
            "source": "http://localhost:8000/",
            "origin": "http://localhost:8000/posts/13ee5777-87a0-484b-8d7c-6dbaf9f9f027",
            "description": "Nothing",
            "content": "Welcome to the cmput404-project wiki!\r\n\r\n//TODO: Table of content\r\n\r\n## Database Design\r\n\r\n## Storyboard\r\n\r\n###Homepage - sign in/up\r\n![Homepage - sign in/up](https://s18.postimg.org/w97zoyytl/IMG_9375.jpg)\r\n\r\n###Profile - edit profile\r\n![](https://s18.postimg.org/gnvq24t6x/IMG_9390.jpg)\r\n\r\n###Post - make/edit a post\r\n![](https://s18.postimg.org/4aivv83ih/IMG_9391.jpg)\r\n\r\n###Post - delete a post\r\n![](https://s18.postimg.org/aphwrwa89/IMG_9395.jpg)\r\n\r\n###Post - add an image to a post\r\n![](https://s18.postimg.org/ni60rtlu1/IMG_9400.jpg)\r\n## API Documentation",
            "category": "Test",
            "author": {
                "id": "7ac13bbe-80c4-4956-b1ab-fdc2f715cf82",
                "displayName": "1",
                "first_name": "Alice",
                "last_name": "WU",
                "email": "alice@Gmail.com",
                "bio": "whxaxes",
                "host": "http://localhost:8000/",
                "github_username": "heykevin"
            },
            "visibility": "FRIENDS",
            "publish_time": "2016-11-04T07:32:01.882090Z",
            "content_type": "text/plain",
            "comments": []
        }
    ],
    "next": "http://localhost:8000/author/posts/?page=2&size=2",
    "query": "posts",
    "size": 10,
    "previous": null
}
```
  </p>
</details>
----

####GET /author/<authorID>
- returns a specific author's profile

<details>
  <summary>Example response</summary>
  <p>
```html
GET /author/7ac13bbe-80c4-4956-b1ab-fdc2f715cf82/ HTTP/1.1
```
  </p>
</details>

<details>
  <summary> Example response </summary>
  <p>
```json
{
    "id": "7ac13bbe-80c4-4956-b1ab-fdc2f715cf82",
    "displayName": "1",
    "first_name": "Alice",
    "last_name": "WU",
    "email": "alice@Gmail.com",
    "bio": "whxaxes",
    "host": "http://localhost:8000/",
    "github_username": "heykevin",
    "friends": [
        {
            "id": "300a0429-eaf3-42eb-b209-670dd55bf4e7",
            "displayName": "4",
            "first_name": "",
            "last_name": "",
            "email": "",
            "bio": "null",
            "host": "http://localhost:8000/",
            "github_username": "ulicenix"
        },
        {
            "id": "5793fa50-c09f-460a-957b-745831c5560f",
            "displayName": "2",
            "first_name": "2",
            "last_name": "",
            "email": "",
            "bio": "heykevin bio.",
            "host": "http://127.0.0.1:8000/",
            "github_username": "heykevin"
        },
        {
            "id": "c7f98bb7-bd11-4859-863b-e86c7490bd13",
            "displayName": "alicewu",
            "first_name": "",
            "last_name": "",
            "email": "",
            "bio": "life is strange",
            "host": "http://127.0.0.1:8000/",
            "github_username": "ulicenix"
        }
    ],
    "request_sent": [],
    "request_received": []
}
```
  </p>
</details>

----

# Friends API
####GET /friends/\<AuthorID\>
- return friends for specific author

<details>
  <summary>Example Request</summary>
  <p>
```html
GET /friends/7ac13bbe-80c4-4956-b1ab-fdc2f715cf82/ HTTP/1.1
```
  </p>
</details>

<details>
  <summary>Example Response</summary>
  <p>
```json
{
    "authors": [
        "300a0429-eaf3-42eb-b209-670dd55bf4e7",
        "5793fa50-c09f-460a-957b-745831c5560f",
        "c7f98bb7-bd11-4859-863b-e86c7490bd13"
    ],
    "query": "friends"
}
```
  </p>
</details>

----

####GET /friends/\<authorid1\>/\<authorid2\>
- return true if both authors are friends

<details>
  <summary>Example Request and Response</summary>
  <p>
```html
GET http://service/friends/<authorid1>/<authorid2>
 where authorid1 = de305d54-75b4-431b-adb2-eb6b9e546013
 where authorid2 = ae345d54-75b4-431b-adb2-fb6b9e547891
```
```json
# Ask if 2 authors are friends
# responds with:
{
    "query": "friends",
    "authors": [
        "80104571-72b5-49d2-a6c1-fa02e28e91cf",
        "725abd17-150c-4496-8d64-98b6c5ebb9f8"
    ],
    "friends": false
}
```
  </p>
</details>
----

####POST /friends/\<AuthorID\>
- send list of people who you think are friends
- return a list of people who are actually friends

<details>
  <summary>Example Request Body and Response</summary>
  <h5>Request</h5>
  <p>
```json
{
	"query":"friends",
	"author":"db34ca31-8f4d-48d7-a769-62550dc74ae2",
	"authors": [
	    "de305d54-75b4-431b-adb2-eb6b9e546013",
	    "ae345d54-75b4-431b-adb2-fb6b9e547891"
  	]
}
```
  </p>
  <h5>Response</h5>
  <p>
```json
{
  "query": "friends",
  "author": "db34ca31-8f4d-48d7-a769-62550dc74ae2",
  "authors": [
     "ae345d54-75b4-431b-adb2-fb6b9e547891"
  ]
}
```
  </p>
</details>
----

####POST /friendrequest
- Send out a friend request to another author
- Accept to a friend request send from an author
- Delete a friend

<details>
  <summary>Example Request</summary>
  <p>
```json
- send a friend request
{  
   "query":"friendrequest",
   "author":{  
      "id":"80104571-72b5-49d2-a6c1-fa02e28e91cf", #the friend request sender
      "displayName":"kt",
      "host":"http://127.0.0.1:8000/"
   },
   "friend":{  
      "id":"725abd17-150c-4496-8d64-98b6c5ebb9f8", #the friend request receiver
      "displayName":"test",
      "host":"https://api-bloggyblog404.herokuapp.com/admin/web_api/author/add/"
   }
}

- accept a friend request is just send a friend request with author and friend reversed.
{  
   "query":"friendrequest",
   "author":{
      "id":"725abd17-150c-4496-8d64-98b6c5ebb9f8", #the friend request receiver
      "displayName":"test",
      "host":"https://api-bloggyblog404.herokuapp.com/admin/web_api/author/add/"
   },
   "friend":{  
      "id":"80104571-72b5-49d2-a6c1-fa02e28e91cf", #the friend request sender
      "displayName":"kt",
      "host":"http://127.0.0.1:8000/"
   }
}

- unfriend
{  
   "query":"unfriend",
   "author":{  
      "id":"80104571-72b5-49d2-a6c1-fa02e28e91cf", #the unfriend request sender
      "displayName":"kt",
      "host":"http://127.0.0.1:8000/"
   },
   "friend":{  
      "id":"92bf6602-aa10-4707-91fd-d181c3c4dad5",
      "displayName":"aliceonheroku",
      "host":"https://api-bloggyblog404.herokuapp.com/" #the unfriend request receiver
   }
}     
```
  </p>
</details>

----

# Authorization API
####POST /login
- Send authentication credentials and receive author

<details>
  <summary>Example Request</summary>
  <p>
```html
POST /login
Authorization: Basic a3Q6a3Q=

```
  </p>
</details>
----

<details>
  <summary>Example Response</summary>
  <p>
```json
{  
   "author":{  
      "id":"80104571-72b5-49d2-a6c1-fa02e28e91cf",
      "displayName":"kt",
      "first_name":"",
      "last_name":"",
      "email":"",
      "bio":null,
      "host":"http://127.0.0.1:8000/",
      "github_username":null,
      "friends":[  
      ],
      "request_sent":[ 
      ],
      "request_received":[  
      ]
   }
}

```
  </p>
</details>
----

# Comments API

####GET /post/postID/comments
- Send authentication credentials and receive comment

<details>
  <summary>Example Request</summary>
  <p>
```html
GET http://api-bloggyblog404.herokuapp.com/posts/15d6a961-952a-495b-bdba-0ecb8d299b17/comments
Authorization: Basic a3Q6a3Q=
```
  </p>
</details>
----

<details>
  <summary>Example Response</summary>
  <p>
```json
{
    "size": 20,
    "count": 4,
    "next": null,
    "comments": [
        {
            "id": "1fa46c21-c50b-46dd-9127-de6d94b7a33a",
            "guid": "1fa46c21-c50b-46dd-9127-de6d94b7a33a",
            "comment": "# Markdown, will ya?",
            "author": {
                "id": "c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f",
                "displayName": "http://cmput404f16t04dev.herokuapp.com/api/author/c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f/__cierra",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": null,
                "host": "http://cmput404f16t04dev.herokuapp.com/api",
                "github": "http://http://github.com/torvalds",
                "url": "http://cmput404f16t04dev.herokuapp.com/api/author/c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f/"
            },
            "pubDate": "2016-11-30T05:31:27.277723Z",
            "published": "2016-11-30T05:31:27.277723Z",
            "post": "15d6a961-952a-495b-bdba-0ecb8d299b17",
            "contentType": "text/x-markdown",
            "foreign_post": null
        },
        {
            "id": "6550810c-a6cc-4e89-a1c3-8d110e280268",
            "guid": "6550810c-a6cc-4e89-a1c3-8d110e280268",
            "comment": "# Markdown, will ya?",
            "author": {
                "id": "c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f",
                "displayName": "http://cmput404f16t04dev.herokuapp.com/api/author/c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f/__cierra",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": null,
                "host": "http://cmput404f16t04dev.herokuapp.com/api",
                "github": "http://http://github.com/torvalds",
                "url": "http://cmput404f16t04dev.herokuapp.com/api/author/c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f/"
            },
            "pubDate": "2016-11-30T05:31:27.288249Z",
            "published": "2016-11-30T05:31:27.288249Z",
            "post": "15d6a961-952a-495b-bdba-0ecb8d299b17",
            "contentType": "text/x-markdown",
            "foreign_post": null
        },
        {
            "id": "6016cf02-a6a8-4462-8f5a-e811abaf7848",
            "guid": "6016cf02-a6a8-4462-8f5a-e811abaf7848",
            "comment": "Normal text",
            "author": {
                "id": "c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f",
                "displayName": "http://cmput404f16t04dev.herokuapp.com/api/author/c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f/__cierra",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": null,
                "host": "http://cmput404f16t04dev.herokuapp.com/api",
                "github": "http://http://github.com/torvalds",
                "url": "http://cmput404f16t04dev.herokuapp.com/api/author/c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f/"
            },
            "pubDate": "2016-11-30T05:31:37.727280Z",
            "published": "2016-11-30T05:31:37.727280Z",
            "post": "15d6a961-952a-495b-bdba-0ecb8d299b17",
            "contentType": "text/x-markdown",
            "foreign_post": null
        },
        {
            "id": "66df2d83-da26-4318-8622-4d2720cdb7d5",
            "guid": "66df2d83-da26-4318-8622-4d2720cdb7d5",
            "comment": "That's pretty cool",
            "author": {
                "id": "0cc8bbf7-76c7-482e-bf34-17c3d155a048",
                "displayName": "http://cmput404f16t04dev.herokuapp.com/api/author/0cc8bbf7-76c7-482e-bf34-17c3d155a048/__cashews",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": null,
                "host": "http://cmput404f16t04dev.herokuapp.com/api",
                "github": "",
                "url": "http://cmput404f16t04dev.herokuapp.com/api/author/0cc8bbf7-76c7-482e-bf34-17c3d155a048/"
            },
            "pubDate": "2016-11-30T05:15:43.279235Z",
            "published": "2016-11-30T05:15:43.279235Z",
            "post": "15d6a961-952a-495b-bdba-0ecb8d299b17",
            "contentType": "text/plain",
            "foreign_post": null
        }
    ],
    "previous": null,
    "query": "comments"
}
```
  </p>
</details>
----


####POST /post/postID/comments
- Send authentication credentials and receive comment

<details>
  <summary>Example Request</summary>
  <p>
```html
POST http://api-bloggyblog404.herokuapp.com/posts/73f9845b-e70d-46c9-9f31-1d41b2f4bdd7/comments/
Authorization: Basic a3Q6a3Q=
```
  </p>
</details>
----

<details>
  <summary>Example Response</summary>
  <p>
```json
    {
            "id": "1fa46c21-c50b-46dd-9127-de6d94b7a33a",
            "guid": "1fa46c21-c50b-46dd-9127-de6d94b7a33a",
            "comment": "# Markdown, will ya?",
            "author": {
                "id": "c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f",
                "displayName": "cierra",
                "first_name": "",
                "last_name": "",
                "email": "",
                "bio": null,
                "host": "http://cmput404f16t04dev.herokuapp.com/api",
                "github": "http://http://github.com/torvalds",
                "url": "http://cmput404f16t04dev.herokuapp.com/api/author/c5a83b1f-e201-40fd-8762-6c8a9a6f1b9f/"
            },
            "pubDate": "2016-11-30T05:31:27.277723Z",
            "published": "2016-11-30T05:31:27.277723Z",
            "post": "15d6a961-952a-495b-bdba-0ecb8d299b17",
            "contentType": "text/x-markdown",
            "foreign_post": null
        }
```
  </p>
</details>
----