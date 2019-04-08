# Usage of Ajax
Ajax is used almost everywhere in our project. The identity of current user (the user who initiated the request) will be identified by a header `x-request-user-id: request_user_id`. `request_user_id` will be declared as long as the page is loaded, by `request.user.id`.

In front end, the following APIs are sent via `XMLHTTPRequest`:
* [`GET /author/{author_id}/friends`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#1)
* [`GET /author/posts`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#1)
* [`GET /author/{author_id}/madepost`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#3)
* [`GET /author/{author_id}/follower`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#1)
* [`GET /author/{author_id}/following`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#2)
* [`GET /friendrequest`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#2)
* [`GET /posts/{post_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#2)
* `GET /posts/view/github`

The following APIs are sent via `fetch`:
* [`POST /posts/{post_id}/comments`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Comments-API#1)
* [`PUT /posts/{post_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#endpoint-authorposts)
* [`POST /author/posts`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#endpoint-authorposts)
***

### [Home Page](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Page-Explanation#home-page)
The following APIs are used:
* [`GET /author/{author_id}/friends`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#1)
    * To get the number of friends of current user.
* [`GET /author/posts`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#1)
    * To get all posts visible to current user.
* [`GET /author/{author_id}/madepost`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#3)
    * To get the number of post made by current user.
* [`GET /author/{author_id}/follower`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#1)
    * To get the number of followers of current user.
* [`GET /author/{author_id}/following`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#2)
    * To get the number of authors that current user is following.
* [`GET /friendrequest`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#2)
    * To get the number of friend requests that current user didn't respond.
* `GET /posts/view/github`
    * To get all github feeds.
* [`POST /posts/{post_id}/comments`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Comments-API#1)
    * To add comments on the post identified by `post_id`.
* [`DELETE /posts/{post_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#endpoint-postspost_id)
    * To delete the post identified by `post_id`

***

### [Profile Page](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Page-Explanation#profile-page)
APIs used in this page are mainly based on user being viewed (the author current user is watching). 

The following APIs are used:
* [`GET /author/{user_be_viewed_id}/friends`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#1)
    * To get the number of friends of user being viewed.
* [`GET /author/{user_be_viewed_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Author-related-API#1)
    * To get the profile of user being viewed.
* [`GET /author/{user_be_viewed_id}/posts`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#4)
    * To get the number of posts made by user being viewed that are visible to current user.
    * To get the posts made by user being viewed that are visible to current user.
    * This API is used twice for different purposes. 
        * The first usage is for updating the statistics showing on the profile card on the left.
        * The second usage is for populating the post cards showing on the right.
* [`POST /posts/{post_id}/comments`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Comments-API#1)
    * To add comments on the post identified by `post_id`.

The following API is used only when user are viewing his/her own profile page:
* [`DELETE /posts/{post_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#endpoint-postspost_id)
    * To delete the post identified by `post_id`

The following API is used only when user are viewing other user's profile page:
* [`POST /friendrequest`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#2)
    * To send friend request to the user being viewed.

The following APIs are used only when viewing profile of authors who are on local server:
* [`GET /author/{author_id}/follower`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#1)
    * To get the number of followers of current user.
* [`GET /author/{author_id}/following`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#2)
    * To get the number of authors that current user is following.


***

### [Friend List Page](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Page-Explanation#friend-list-page)
The following API is used on this page:
* [`GET /author/{user_be_viewed_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Author-related-API#1)
    * To get detailed information about friends of user being viewed

***

### [Single Post Page](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Page-Explanation#single-post-page)
The following API is used on this page:
* [`GET /posts/{post_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#2)
    * To get detailed information about the post current user is viewing.
* [`POST /posts/{post_id}/comments`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Comments-API#1)
    * To add comments on the post identified by `post_id`.

***

### [Create Post Page](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Page-Explanation#create-post-page)
The following API is used on this page:
* [`POST /author/posts`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#endpoint-authorposts)
    * To create a post.

***

### [Edit Post Page](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Page-Explanation#edit-post-page)
The following API is used on this page:
* [`GET /posts/{post_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#endpoint-postspost_id)
    * To get current information about the post identified by `post_id`
* [`PUT /posts/{post_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#endpoint-authorposts)
    * To create a post.