Webserver/host is https://c404posties.herokuapp.com/

We use Token based authentication. To authenticate, include the header: Authenticate: Token <token>

An example token is 4140681e29230d94ef34d818c6ea49dd7cf4c08e, with UUID of 00bc27728ede481fbdc04066d75dcb85 to get the Author.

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

## **(PLEASE NOTE: the host may vary so all examples from this point forward use localhost on port 8000. All examples user cURL)**

### **Viewing posts:**
To view all posts by an author, make a GET request to the first endpoint, and to see a specific post, make a GET request to the second endpoint.
All posts that are not private are returned regardless of authentication passed. If a user is not allowed to see a post (the post's author has made it private), authentication must be passed to see this post. Here are some examples on how to view posts with these endpoints:

View all posts by author with *<unique_user_id>*

- curl http://localhost:8000/author/*<unique_user_id>*/posts/
- curl http://localhost:8000/author/*<unique_user_id>*/posts/ H 'Authorization: Token *<author_api_token>*'

Example response:


[

    {
        "post_id": 252376072,

        "user_id": "bf8765cdf691488aaea2b8e200c6be80",

        "title": "dqw",

        "description": "",

        "markdown": false,

        "content": "",

        "image": "0",

        "privfriends": false,

        "timestamp": "2021-03-27 23:43:40.044492",

        "id": "http://127.0.0.1:8000/author/bf8765cdf691488aaea2b8e200c6be80/posts/252376072",

        "author": {

            "id": "http://http://127.0.0.1:8000/author/bf8765cdf691488aaea2b8e200c6be80",

            "host": "http://127.0.0.1:8000/",

            "displayName": "qw",

            "url": "http://127.0.0.1:8000/firstapp/8",

            "github": ""

        }
    }
]

You can do https://c404posties.herokuapp.com/posts to retrieve all public posts

View post with *<unique_post_id>* by author with *<unique_user_id>*

- curl http://localhost:8000/author/*<unique_user_id>*/posts/*<unique_post_id>*
- curl http://localhost:8000/author/*<unique_user_id>*/posts/*<unique_post_id>* H 'Authorization: Token *<author_api_token>*'


### **Creating posts:**
Creating a post can be done in one of two ways: envoking a POST request to the first endpoint (which randomly creates a unique post id for the newly created post), or envoking a PUT request to the second endpoint (which creates a post with the supplied *<unique_post_id>*). Please note that if a post with *<unique_post_id>* already exists, a 409 response will be returned, letting the client the post already exists, and perhaps they meant to send a PUT request. Authentication MUST be passed in order to successfully create a post. Here are some examples on how to create posts with these endpoints (note that the following parameters listed in the examples MUST be supplied):

Create a post with randomly assigned unique id

- curl --data "title=start&description=desc&markdown=0&content=hello&privfriends=0" http://localhost:8000/author/*<unique_user_id>*/posts/ -H 'Authorization: Token *<author_api_token>*'
- curl --data '{"title":"start","description":"desc","markdown":0,"content":"hello","privfriends":0}' http://localhost:8000/author/*<unique_user_id>*/posts/ -H 'Authorization: Token *<author_api_token>*' -H 'Content-Type: application/json'

Create a post with *<unique_post_id>*

- curl -X PUT --data "title=start&description=desc&markdown=0&content=hello&privfriends=0" http://localhost:8000/author/*<unique_user_id>*/posts/*<unique_post_id>* -H 'Authorization: Token *<author_api_token>*'
- curl -X PUT --data '{"title":"start","description":"desc","markdown":0,"content":"hello","privfriends":0}' http://localhost:8000/author/*<unique_user_id>*/posts/*<unique_post_id>* -H 'Authorization: Token *<author_api_token>*' -H 'Content-Type: application/json'


### **Modifying posts:**
To modify a post, send a POST request to the second endpoint, and the post with *<unique_post_id>*, belonging to the author with *<unique_user_id>* will be modified. Please note that if the post with *<unique_post_id>*,  a 404 response will be returned, as this method is for modifying existing posts. Authentication MUST be passed in order to successfully modify a post. Here are some examples on how to modify posts with thi endpoint (note that the following parameters listed in the examples MUST be supplied):

Modify a post with *<unique_post_id>*

- curl --data "title=start&description=desc&markdown=0&content=hello&privfriends=0" http://localhost:8000/author/*<unique_user_id>*/posts/*<unique_post_id>* -H 'Authorization: Token *<author_api_token>*'
- curl --data '{"title":"start","description":"desc","markdown":0,"content":"hello","privfriends":0}' http://localhost:8000/author/*<unique_user_id>*/posts/*<unique_post_id>* -H 'Authorization: Token *<author_api_token>*' -H 'Content-Type: application/json'

### **Deleting posts:**
To delete apost, send a DELETE request to the second endpoint, and the post with *<unique_post_id>*, belonging to the author with *<unique_user_id>* will be deleted. Please note that if the post with *<unique_post_id>*,  a 404 response will be returned, as this method is for deleting existing posts. Authentication MUST be passed in order to successfully delete a post. Here is an example on how to delete posts with this endpoint:

Delete a post with *<unique_post_id>*

- curl -X DELETE http://localhost:8000/author/*<unique_user_id>*/posts/*<unique_post_id>* H 'Authorization: Token *<author_api_token>*'



# **Likes:**

GET a list of likes from other authors on author_id’s post post_id

curl https://c404posties.herokuapp.com/author/743a2d46c7074250a8739b40eb42b5fc/posts/120902739/likes/

should return

{"type": "post likes", "items": [{"type": "like", "author": {"id": "http://http://c404posties.herokuapp.com/author/743a2d46c7074250a8739b40eb42b5fc", "host": "http://c404posties.herokuapp.com/", "displayName": "jk", "url": "http://c404posties.herokuapp.com/firstapp/9", "github": ""}, "object": "/author/743a2d46c7074250a8739b40eb42b5fc/posts/120902739/likes/"}]}

GET list what public things author_id liked(only have post likes for now).

curl https://c404posties.herokuapp.com/author/743a2d46c7074250a8739b40eb42b5fc/liked/

should return

{"type": "liked", "items": [{"type": "like", "author": {"id": "http://http://c404posties.herokuapp.com/author/743a2d46c7074250a8739b40eb42b5fc", "host": "http://c404posties.herokuapp.com/", "displayName": "jk", "url": "http://c404posties.herokuapp.com/firstapp/9", "github": ""}, "object": "http://c404posties.herokuapp.com/author/743a2d46c7074250a8739b40eb42b5fc/posts/120902739"}]}


# **Author:**

GET the Author with http://c404posties.herokuapp.com/author/{UUID}:
For example:

curl https://c404posties.herokuapp.com/author/d1443a791a2e4f3fb889a828cce0a716

returns:

{"id": "http://http://c404posties.herokuapp.com/author/d1443a791a2e4f3fb889a828cce0a716", "host": "http://c404posties.herokuapp.com/", "displayName": "qweqweqwe", "url": "http://c404posties.herokuapp.com/firstapp/28", "github": ""}

POST the Author with http://c404posties.herokuapp.com/author/{UUID}, can only update Github and DisplayName. Must include both parameters.

# **Comment:**

The endpoints for interacting with user comments are the following:

/author/<user_id>/posts/<post_id>/commentpost/ and /author/<user_id>/posts/<post_id>/viewComments/

where the former endpoint is used to:

-create comment for a post with unique post id created by a user with unique user id. It can be mainly performed using POST method to update the comment data in the server.

the latter endpoint is used to:

-view comments created for the post with unique post id create by the user with unique user id. It can be mainly performed using GET method to retrieve the comment data in the server.

View Comments:

GET list of comments on a post with unique post_id from other authors with their user_id.

curl GET https://c404-project.herokuapp.com/author/3/posts/4375/viewComments/

should return:

{"type":"comment","author":{"type":"author","id":"http://c404-project.herokuapp.com/author/3","url":"http://c404-project.herokuapp.com/author/3","host":"http://c404-project.herokuapp.com/","displayName":"hf","github":""},"comment":"a bunch of string","contentType":"text","published":"2021-03-28T17:53+00:00","id":"http://c404-project.herokuapp.com/author/3/posts/4735/commentpost/2190234"}

However, it is not returning the expected format currently.

Create Comments:

Create a new comment on the post with unique post_id created by author with specific user_id.



