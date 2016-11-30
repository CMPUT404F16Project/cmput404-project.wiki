### Completed User Stories
----------------------
1. As an author I want to make posts.
2. As an author, posts I create can link to images.
3. As an author, posts I create be private to me
4. As an author, posts I create be private to my friends
5. As an author, posts I create be private to friends of friends
6. As an author, posts I create be private to only friends on my host ****Works/Tested with Remote Nodes****
7. As an author, posts I create can be public
8. As an author, posts I make can be in simple plain text
9. As an author, posts I make can be in markdown
10. As a server admin, I want to host multiple authors on my server
11. As an author, I want to pull in my github activity to my “stream”
12. As an author, I want to post posts to my “stream”
13. As an author, I want to delete my own posts.
14. As an author, I want to befriend local authors
15. As an author, I want un-befriend local and remote authors ****Works/Tested with Remote Nodes****
16. As an author, I want to be able to use my web-browser to manage my profile
17. As an author, I want to be able to use my web-browser to manage/author my posts
18. As a server admin, I want to be able add, modify, and remove authors.
19. As a server admin, I want a restful interface for most operations
20. As an author, other authors cannot modify my data
21. As an author, my server will know about my friends ****Works/Tested with Remote Nodes****
22. As an author, I want to know if I have friend requests.****Works/Tested with Remote Nodes****
23. As an author I should be able to browse the public posts of everyone ****Works/Tested with Remote Nodes****
24. As an author I should be able to browse the posts of others depending on my status ****Works/Tested with Remote Nodes****
26. As a server admin, images can be hosted on my server.
27. As an author, I want a consistent identity per server. 
28. As a server admin, I want to share or not share posts with users on other servers.
29. ~~As a server admin, I want to share or not share images with users on other servers.~~(Not a valid story anymore 😢 )
30. As an author, I want to befriend remote authors
31. ~~As an author, I want to feel safe about sharing images and posts with my friends – images should not publicly accessible without authentication.~~ (Not a valid story anymore 😢, but our code has the capability to accomplish this with only two lines' fix.)
32. As a server admin, I want to be able allow users to sign up but require my OK to finally be on my server
33. As a server admin, I don’t want to do heavy setup to get the posts of my author’s friends.
34. As an author, I want to comment on posts that I can access
35. As an author, When I befriend someone it follows them, only when the other authors befriends me do I count as a real friend.
36. As a server admin, I want to be able to add nodes to share with
37. As a server admin, I want to be able to remove nodes and stop sharing with them.
38. As a server admin, I can limit nodes connecting to me via authentication.
39. As a server admin, node to node connections can be authenticated with HTTP Basic Auth
40. As a server admin, I can disable the node to node interfaces for connections that are not authenticated!

### Demo Script
---------------
0. Introduce our team. 
    * Josh, Philip, Xuping, Kevin, and Alice
1. First show our official demo video, which showcases most of the UI features, such as 
    * sign up
    * make posts with images hosted on our server in markdown/simple text
    * comment on accessible posts
    * modify profiles
    * view posts available to the authenticated author
    * view github activity
    * edit/delete current author's own posts
    * un-befriend and befriend with local and remote authors
    * [![IMAGE ALT TEXT](https://i.vimeocdn.com/video/605168042_260x146.jpg)](https://vimeo.com/193474454)(1:51)

2. Address Milestone 1 Feedback:
    * Because our interpretation of FOAF was pretty literal, showing only FOAF posts to friends of a friend. Now we've improved FOAF to include friends of a friend and friends.
    * [![IMG](https://i.vimeocdn.com/video/605407579_260x146.jpg)](https://vimeo.com/193652762)

3. Admin demo: 
    * Users administration
    * [![IMAGE TEXT STUFF](https://i.vimeocdn.com/video/605396166_260x146.jpg)](https://vimeo.com/193643907)
    * Nodes administration - add/delete + authentication (xuping or kevin)

4. Remote Interactions Demo:
    * Befriend remote authors
    * Un-befriend remote authors
    * View posts from remote authors
    * [![IMAGE TEXT](https://i.vimeocdn.com/video/605405887_260x146.jpg)](https://vimeo.com/193651424)