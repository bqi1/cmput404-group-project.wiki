To implement the user story, "Server admin can optionally have users sign up with their permission", the Setting Model was created with a Boolean (Usersneedauthentication) of whether the user needs to be authorized when signing up. If set to True, when a user signs up, the admin must navigate to the Author object relating to that user, and turn that user's Boolean (authorized) to True if they want that user to be able to access the server. If set to False, the user automatically has their authorized Boolean set to True. The Setting object is a singleton.

Node Model is to establish connections to other servers. After saving the host and authentication username/password, the server can iterate through each Node to perform requests to those servers.

Comment Model represents the comments on the server. It contains reference to the post id, comment id, content, from which user, and to which user (represented by their consistent id)

Public Image Model is where it stores images on the server.

Author Model represents authors on the server. They store username/display name, github link/username, host, userid for the server, email, name, and their consistent id used to access their JSON objects.

Friends List has list of all server's author's friends for each author.

Friend Requests connects 2 authors together whenever one makes a friend request.

Post contains reference to the content, markdown, image, author model, post id, timestamp.