# Usage of Ajax
Ajax is used almost everywhere in our project.


### Home Page
The following APIs are used:
* [`/author/{author_id}/friends`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#1)
    * To get the number of friends of current user.
* `/author/{author_id}/madepost`
    * To get the number of post made by current user.
* `/author/{author_id}/follower`
    * To get the number of followers of current user.
* `/author/{author_id}/following`
    * To get the number of authors that current user is following.
* [`/author/posts`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#1)
    * To get all posts visible to current user.
* `/post/view/github`
    * To get all github feeds.

### Profile Page
The following APIs are used:
* [`/author/{user_be_viewed_id}/friends`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#1)
    * To get the number of friends of user being viewed.
* [`/author/{user_be_viewed_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Author-related-API#1)
    * To get the profile of current user.
* [`/author/{user_be_viewed_id}/posts`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#4)
    * To get the number of posts made by user being viewed that are visible to current user.
    * To get the posts made by user being viewed that are visible to current user.
    * This API is used twice for different purposes. 
        * The first usage is for updating the statistics showing on the profile card on the left.
        * The second usage is for populating the post cards showing on the right.

The following APIs are used only when viewing profile of authors who are on local server:
* `/author/{user_be_viewed_id}/follower`
    * To get the number of followers of user being viewed.
* `/author/{user_be_viewed_id}/following`
    * To get the number of authors that user being viewed is following.


