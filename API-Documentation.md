The Webserver is https://c404posties.herokuapp.com/

We use Basic Authentication. An example admin authentication (*<author_username>* : *<author_password>*) is AdminB:AdminB and an example normal user authentication is NormalUser:Pass


# **POSTING:**

## **The webservice allows users to view, create, modify, and delete posts via API endpoints. The allowed methods to do this are GET, POST, PUT, and DELETE. Below are detailed instructions and examples of the endpoints, and the methods used to interact with posts:**

### **The endpoints:**

Below are the two endpoints used to interact with posts:

/author/*<unique_user_id>*/posts/

/author/*<unique_user_id>*/posts/*<unique_post_id>*

The first endpoint is for:
- viewing all posts by the author with *<unique_user_id>*
- creating a post for the author with *<unique_user_id>* with a randomly assigned unique post id
These two functions are performed via GET and POST requests respectively. POST requests to this endpoint require authentication.

The second endpoint is for:
- viewing a post with *<unique_post_id>* by the author with *<unique_user_id>*
- modifying a post with *<unique_post_id>* by the author with *<unique_user_id>*
- creating a post for the author with *<unique_user_id>* with a post id of *<unique_post_id>*
- modifying a post with *<unique_post_id>* by the author with *<unique_user_id>*
These four functions are perforemd via GET, POST, PUT and DELETE requests respectively. POST, PUT, and DELETE requests to this endpoint require authentication.

## **(PLEASE NOTE: All examples user cURL)**


### **Authenticating posts**
For all actions that require authentication, there are 2 ways to do it:
- Through basicauth: in cURL, pass -u *<author_username>* : *<author_password>*
- Through tokenauth: in cURL, pass -H "Authorization: Token *<author_api_token>*"

### **Viewing posts:**
To view all posts by an author, make a GET request to the first endpoint, and to see a specific post, make a GET request to the second endpoint.
All posts that are not private are returned regardless of authentication passed. If a user is not allowed to see a post (the post's author has made it private), authentication must be passed to see this post. Here are some examples on how to view posts with these endpoints:

View all posts by author with *<unique_user_id>*

- curl https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/
- curl https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/ -u *<author_username>* : *<author_password>*

Example response:

[

    {

        "type": "post",

        "title": "A title",

        "id": "http://localhost:8000/author/30dafcfa0c1647ca933f37f354e39a13/posts/99969743",

        "source": "http://lastplaceigotthisfrom.com/posts/yyyyy",

        "origin": "http://localhost:8000/posts",

        "description": "A post",

        "contentType": "text/plain",

        "content": "Some content",

        "categories": [],

        "count": 0,

        "size": 0,

        "comments": [],

        "visibility": [
            "PUBLIC"
        ],

        "unlisted": false,

        "post_id": 99969743,

        "user_id": "30dafcfa0c1647ca933f37f354e39a13",

        "image": "0",

        "markdown": false,

        "privfriends": false,

        "published": "2021-04-01 18:41:12.209071",

        "author": {

            "id": "http://http://localhost:8000/author/30dafcfa0c1647ca933f37f354e39a13",

            "host": "http://localhost:8000/",

            "displayName": "kandrosc",

            "url": "http://localhost:8000/firstapp/13",

            "github": ""

        }

    }

]

You can do https://c404posties.herokuapp.com/posts to retrieve all public posts from our server exclusively. It will return a list of posts.

View post with *<unique_post_id>* by author with *<unique_user_id>*

- curl https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/*<unique_post_id>*
- curl https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/*<unique_post_id>* -u *<author_username>* : *<author_password>*


### **Creating posts:**
Creating a post can be done in one of two ways: envoking a POST request to the first endpoint (which randomly creates a unique post id for the newly created post), or envoking a PUT request to the second endpoint (which creates a post with the supplied *<unique_post_id>*). Please note that if a post with *<unique_post_id>* already exists, a 409 response will be returned, letting the client the post already exists, and perhaps they meant to send a PUT request. Authentication MUST be passed in order to successfully create a post. Here are some examples on how to create posts with these endpoints (note that the following parameters listed in the examples MUST be supplied):

Create a post with randomly assigned unique id

- curl --data "title=start&description=desc&markdown=0&content=hello&privfriends=0&unlisted=0" https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/ -u *<author_username>* : *<author_password>*
- curl --data '{"title":"start","description":"desc","markdown":0,"content":"hello","privfriends":0,"unlisted":0}' https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/ -u *<author_username>* : *<author_password>*' -H 'Content-Type: application/json'

Create a post with *<unique_post_id>*

- curl -X PUT --data "title=start&description=desc&markdown=0&content=hello&privfriends=0&unlisted=0" https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/*<unique_post_id>* -u *<author_username>* : *<author_password>*
- curl -X PUT --data '{"title":"start","description":"desc","markdown":0,"content":"hello","privfriends":0,"unlisted":0}' https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/*<unique_post_id>* -u *<author_username>* : *<author_password>* -H 'Content-Type: application/json'


### **Modifying posts:**
To modify a post, send a POST request to the second endpoint, and the post with *<unique_post_id>*, belonging to the author with *<unique_user_id>* will be modified. Please note that if the post with *<unique_post_id>*,  a 404 response will be returned, as this method is for modifying existing posts. Authentication MUST be passed in order to successfully modify a post. Here are some examples on how to modify posts with thi endpoint (note that the following parameters listed in the examples MUST be supplied):

Modify a post with *<unique_post_id>*

- curl --data "title=start&description=desc&markdown=0&content=hello&privfriends=0&unlisted=0" https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/*<unique_post_id>* -u *<author_username>* : *<author_password>*
- curl --data '{"title":"start","description":"desc","markdown":0,"content":"hello","privfriends":0,"unlisted":0}' https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/*<unique_post_id>* -u *<author_username>* : *<author_password>* -H 'Content-Type: application/json'

### **Deleting posts:**
To delete apost, send a DELETE request to the second endpoint, and the post with *<unique_post_id>*, belonging to the author with *<unique_user_id>* will be deleted. Please note that if the post with *<unique_post_id>*,  a 404 response will be returned, as this method is for deleting existing posts. Authentication MUST be passed in order to successfully delete a post. Here is an example on how to delete posts with this endpoint:

Delete a post with *<unique_post_id>*

- curl -X DELETE https://c404posties.herokuapp.com/author/*<unique_user_id>*/posts/*<unique_post_id>* -u *<author_username>* : *<author_password>*



# **Likes:**

GET a list of likes from other authors on author_id’s post post_id

curl https://c404posties.herokuapp.com/author/743a2d46c7074250a8739b40eb42b5fc/posts/120902739/likes/

should return

{"type": "post likes", "items": [{"type": "like", "author": {"id": "http://http://c404posties.herokuapp.com/author/743a2d46c7074250a8739b40eb42b5fc", "host": "http://c404posties.herokuapp.com/", "displayName": "jk", "url": "http://c404posties.herokuapp.com/firstapp/9", "github": ""}, "object": "/author/743a2d46c7074250a8739b40eb42b5fc/posts/120902739/likes/"}]}

GET list what public things author_id liked(only have post likes for now).

curl https://c404posties.herokuapp.com/author/743a2d46c7074250a8739b40eb42b5fc/liked/

should return

{"type": "liked", "items": [{"type": "like", "author": {"id": "http://http://c404posties.herokuapp.com/author/743a2d46c7074250a8739b40eb42b5fc", "host": "http://c404posties.herokuapp.com/", "displayName": "jk", "url": "http://c404posties.herokuapp.com/firstapp/9", "github": ""}, "object": "http://c404posties.herokuapp.com/author/743a2d46c7074250a8739b40eb42b5fc/posts/120902739"}]}

So far, we cannot send likes to other servers yet.


# **Author:**

GET the Author with http://c404posties.herokuapp.com/author/{UUID}:
For example:

curl https://c404posties.herokuapp.com/author/d1443a791a2e4f3fb889a828cce0a716

returns:

{"id": "http://c404posties.herokuapp.com/author/d1443a791a2e4f3fb889a828cce0a716", 


"host": "http://c404posties.herokuapp.com/",

 "displayName": "qweqweqwe", 

"url":  "http://c404posties.herokuapp.com/firstapp/28", 

"github": "",

"type": "author"}

POST the Author with http://c404posties.herokuapp.com/author/{UUID}, can only update Github and displayName. Must include both parameters. Must be authenticated or is a super user.

For example:
curl --data "github=na&displayName=Banana" -u pickle:cheese https://c404posties.herokuapp.com/author/9f92c599f2c0423f80ef5d45300149c9

# **Comment:**

The endpoints for interacting with user comments are the following:

/author/<user_id>/posts/<post_id>/comment/ and 

/author/<user_id>/posts/<post_id>/comments/ and

where the former endpoint is used to:

-create comment for a public post with unique post id created by a user with unique user id. It can be mainly performed using POST method to update the comment data in the server.

the latter endpoint is used to:

-view comments created for the post with unique post id create by the user with unique user id. It can be mainly performed using GET method to retrieve the comment data in the server.


      {
          "type":"comment",
      	  "author":{
              "type":"author",
      	      # ID of the Author (UUID)
              "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
              # url to the authors information
              "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
      	      "host":"http://127.0.0.1:5454/",
      	      "displayName":"Greg Johnson",
      	      # HATEOS url for Github API
      	      "github": "http://github.com/gjohnson"
          }
          "comment":"Sick Olde English",
          "contentType":"text/markdown",
          # ISO 8601 TIMESTAMP
          "published":"2015-03-09T13:07:04+00:00",
          # ID of the Comment (UUID)
          "id":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e/posts/de305d54-75b4-431b-adb2-eb6b9e546013/comments/f6255bb01c648fe967714d52a89e8e9c",
      }


## **Posting Comments on Public Posts**:

Requires Basic Authentication

Data required is "author" and "comment".

"author" is a dictionary with information about the author that sent the comment. For example:

{"id": "http://c404posties.herokuapp.com/author/d1443a791a2e4f3fb889a828cce0a716",
 

"host": "http://c404posties.herokuapp.com/", "displayName": "qweqweqwe", "url":
 

"http://c404posties.herokuapp.com/firstapp/28", "github": ""}


"comment" is a plaintext representation of the comment to be added.


## **View Comments**:

Sending a GET request to the view comments of a post url allows users to view a list of comments on a post with unique post_id from other authors with their user_id.

For example:
use curl GET https://c404posties.herokuapp.com/author/cb7bbe0833ec4c6da222e4954b57a55a/posts/91177675/comments/

returns the following:

{"type":"comment",
"author":
{
"type":"author",
"id":"http://c404posties.herokuapp.com/author/cb7bbe0833ec4c6da222e4954b57a55a",
"url":"http://c404posties.herokuapp.com/author/cb7bbe0833ec4c6da222e4954b57a55a",
"host":"http://c404posties.herokuapp.com/",
"displayName":"gg1",
"github":""},
"comment":"how are you today",
"contentType":"text/markdown",
"published":"2021-03-28T17:53+00:00",
"id":"http://c404posties.herokuapp.com/author/cb7bbe0833ec4c6da222e4954b57a55a/posts/91177675/comments/1296491645"
}

## **Comment Pagination**
Comments for our posts are paginated. For example, you can go to https://c404posties.herokuapp.com/author/18b3aaea69db4d2aa373d3ae01fbabaf/posts/185469979/comments?page=3&size=2

If page is invalid, an empty list is returned. If size is not specified, default is all comments. If page is not specified, default is all comments.



## **Friends**

We now can search for remote users and go into their profile page to send a friend request.
the URL would looks like http://c404posties.herokuapp.com/author/cb7bbe0833ec4c6da222e4954b57a55a/follow
with the data below 
here is an example of the JSON format:
[
{
          "type": "Follow",      
          "summary":"user1 wants to follow user2",
          "actor":{
              "type":"author",
              "id":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/",
              "url":"https://socialdistributionproject.herokuapp.com/author/f20d3g13-58b4-4fad-8f58-892be8d4b438/",
              "host":"socialdistributionproject.herokuapp.com",
              "displayName":"Name1",
              "github": "http://github.com/gjohnson"
          },
          "object":{
              "type":"author",
              # ID of the Author
              "id":"http://c404posties.herokuapp.com/author/cb7bbe0833ec4c6da222e4954b57a55a",
              # the home host of the author
              "host":"socialdistributionproject.herokuapp.com",
              # the display name of the author
              "displayName":"Name2",
              # url to the authors profile
              "url":"http://c404posties.herokuapp.com/author/cb7bbe0833ec4c6da222e4954b57a55a",
              # HATEOS url for Github API
              "github": "http://github.com/laracroft"
          }
      }
}
]

**How to do follow and friend request:**
**follow**
1.in the search bar on the top of the screen, search for a user.
2.Click the user you are looking for and go into their profile.
3.At the bottom of their profile, you can find a button named follow.
4.Click the follow button and you two will be in the following relationship
5.You can find out follow list and following in your profile, all people follow you can be seen in follow list, and all people you are following can be seen in the following list.

**friend**
1.in the search bar on the top of the screen, search for a user.
2.Click the user you are looking for and go into their profile.
3.At the bottom of their profile, you can find a button named follow.
4.Click the follow button and you two will be in the following relationship
5.You can find out the friend list in your profile, all people be friend with you can be seen in the list

# **Inbox**

GET https://c404posties.herokuapp.com/author/ae80bc0981814bad8a9a9a53a65bc041/inbox

returns the posts sent to inbox of author ae80bc0981814bad8a9a9a53a65bc041

example object : {"type": "inbox", "author": "https://c404posties.herokuapp.com/author/ae80bc0981814bad8a9a9a53a65bc041", "items": []}

POST https://c404posties.herokuapp.com/author/ae80bc0981814bad8a9a9a53a65bc041/inbox

-send a like/post/follow object to ae80bc0981814bad8a9a9a53a65bc041's inbox

like/post/follow objects should match the project description exactly

