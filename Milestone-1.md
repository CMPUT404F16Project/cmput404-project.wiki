Completed User Stories
----------------------

1. As an author I want to make posts.
2. As an author, posts I create can link to images.
3. As an author, posts I create be private to me
4. As an author, posts I create be private to my friends
5. As an author, posts I create be private to friends of friends
6. As an author, posts I create be private to only friends on my host
7. As an author, posts I create can be public
8. As an author, posts I make can be in simple plain text
9. As an author, posts I make can be in markdown
10. As a server admin, I want to host multiple authors on my server
11. As an author, I want to pull in my github activity to my “stream”
12. As an author, I want to post posts to my “stream”
13. As an author, I want to delete my own posts.
14. As an author, I want to befriend local authors
15. As an author, I want un-befriend local and remote authors
16. As an author, I want to be able to use my web-browser to manage my profile***
17. As an author, I want to be able to use my web-browser to manage/author my posts
18. As a server admin, I want to be able add, modify, and remove authors.
19. As a server admin, I want a restful interface for most operations
20. As an author, other authors cannot modify my data
21. As an author, my server will know about my friends
22. As an author, I want to know if I have friend requests.
23. As an author I should be able to browse the public posts of everyone
24. As an author I should be able to browse the posts of others depending on my status

Demo-script
-----------

Github
* Sign up a new account: demo-1 / test123  
* Go to profile, and edit github username “ulicenix”  
    * As an author, I want to be able to use my web-browser to manage my profile
* See the github stream on the dashboard 
    * As an author, I want to pull in my github activity to my “stream”

Befriend
* Sign up a new account: demo-2 / test123
* Go to Friends, and send a request to demo-1
    * As an author, I want to befriend local authors
* Sign up a new account: demo-3 / test123
* Go to friends, and send a request to demo-2
* As demo-1, check friends page accept request from demo-2 ; as demo-2; accept request from demo-3
    * As an author, I want to know if I have friend requests.
* Sign up a new account: demo-4 / test123

````
——— demo-1 <—friend—> demo-2 <—friend—>demo-3
——— demo-1 <—FOAF—-> demo-3
——— demo-1 <—stranger—> demo-4
````

Manage Posts
* Make a post “PUBLIC 1” in Markdown `![My Fav Octocat](https://octodex.github.com/images/pusheencat.png)`and make it PUBLIC
    * - As an author I want to make posts. 
* Go to my posts, edit it. And you can only see your own posts. So  Perm Public Post by Admin is not available, so that users cannot edit other users’ posts.
    * As an author, I want to be able to use my web-browser to manage/author my post
    * As an author, I want to delete my own posts
* Go to my posts delete it


Make Posts
* Make a post “PUBLIC 1” in Markdown `![My Fav Octocat](https://octodex.github.com/images/pusheencat.png)`and make it PUBLIC
    * - As an author, posts I create can link to images. 
    * - As an author, posts I make can be in markdown (commonMark is good) 
    * As an author, posts I create can be public
* Make a post “ONLY ME 1” in simple text “simple text content” and make it PRIVATE to me
    * As an author, posts I create be private to me
    * As an author, posts I make can be in simple plain text
* Make a post “FRIENDS 1” that’s private to my friends
    * As an author, posts I create be private to my friends
* Make a post “LOCAL FRIENDS 1” that’s private to my friends on my local server
    * As an author, posts I create be private to my friends
* Make a post “FOAF 1” that’s private to friends of friends
    * As an author, posts I create be private to friends of friends
* Check the dashboard — see my posts in the stream
    * As an author, I want to post posts to my “stream”


View Posts
* demo-1 should be able to see “PUBLIC 1, ONLY ME 1, FRIENDS 1, FOAF 1” + Perm Public Post by Admin
* demo-2 should be able to see “PUBLIC 1, FRIENDS 1, LOCAL FRIENDS 1” + Perm Public Post by Admin
* demo-3 should be able to see “PUBLIC 1, FOAF 1” + Perm Public Post by Admin
* demo-4 should be able to see “PUBLIC 1” + Perm Public Post by Admin

    * As an author I should be able to browse the public posts of everyone, 
    * As an author I should be able to browse the posts of  others depending on my status

Unfriend
* As demo-1, unfriend demo-2
* Check demo-2’s friend list, no demo-1

Admin Side
* As a server admin, I want to host multiple authors on my server
* As a server admin, I want to be able add, modify, and remove authors.
* As a server admin, I want a restful interface for most operations
* As an author, other authors cannot modify my data — try putting to other author’s posts
