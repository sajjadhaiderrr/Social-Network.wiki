This wiki pages shows all web pages example of our project.

***
### Login Page
[[https://github.com/sajjadhaiderrr/CMPUT404-Project/blob/master/doc/screenshot/login.PNG|alt=Login]]
This will be the first page people will see if they didn't log in.

In login page, users can login to our web service. If user doesn't have an account, we also provide the entry for creating account.

***
### Sign-up Page
[[https://github.com/sajjadhaiderrr/CMPUT404-Project/blob/master/doc/screenshot/signup.PNG|alt=signup]]
In sign-up page, users are able to create an account as an author. Username is an unique identifier, and an UUID will also assigned to each new account automatically. 

Note that new user cannot login as soon as they finished create accounts. They need to wait for web admin to activate their accounts so that they can login.

***
### Home Page
[[https://github.com/sajjadhaiderrr/CMPUT404-Project/blob/master/doc/screenshot/homepage.PNG|alt=homepage]]
This will be the page shown after a user successfully login.

The card on the left: 
* shows statistics of current user. 
* Clicking on each number of redirect the user to another page which shows more detailed information.

The tab on the right of screen 
* shows the post feeds. 
* It displays all posts that are visible to current user. 
* User can view the post in a new web page (which will be discussed later) by click on the post title. 
* User can also view the author's profile of corresponding post by click on the author of the post (will be redirected to a new page as well).
* User can also add comment on the posts.

The navigation bar allows user to:
* View his/her own profile.
* View his/her friends.
* View his/her own posts.
* View friend requests he/she received.
* Search other user on local server based on `display name`.
* Logout.

***
### Profile Page
[[https://github.com/sajjadhaiderrr/CMPUT404-Project/blob/master/doc/screenshot/myprofile.PNG|alt=myprofile]]
Above image is an example of *my profile page*.

The left card shows:
* Statistics of current user. Such as number of friends, followers, etc.
* Personal information. Such as github url, host, etc.
* User can click the *Edit* button to edit his/her profile.

The right section shows:
* All posts made by current user.
* User can edit posts.
* User can delete posts.
* User can add comments on posts.

[[https://github.com/sajjadhaiderrr/CMPUT404-Project/blob/master/doc/screenshot/otherprofile.PNG|alt=otherprofile]]
Above image is an example of *other author's profile page*.
The left card shows:
* Statistics of current user. Such as number of friends, made posts etc. Note that number of followers and authors following will only be shown when viewing other authors on local server.
* Personal information. Such as github url, host, etc.
* User can click the *Follow/Unfollow* button to follow/unfollow the author being viewed. Friend request will be sent when user follows other.


***
### Single Post Page
[[https://github.com/sajjadhaiderrr/CMPUT404-Project/blob/master/doc/screenshot/mysinglepost.PNG|alt=mypost]]
This page shows:
* A post in a single page.
* Comments of corresponding post.
* User can add comments on this post.

***
### Search Result Page
[[https://github.com/sajjadhaiderrr/CMPUT404-Project/blob/master/doc/screenshot/searchresult.PNG|alt=mypost]]
This page shows:
* A list of authors as search results.
* User can click *View More* to view the profile of corresponding author.

***

### Friend List Page
[[https://github.com/sajjadhaiderrr/CMPUT404-Project/blob/master/doc/screenshot/friendlist.PNG|alt=mypost]]
This page shows:
* A list of friends of user being viewed.

### Create Post Page
[[https://github.com/sajjadhaiderrr/CMPUT404-Project/blob/master/doc/screenshot/createpost.PNG|alt=Login]]
This page is for creating post. User can select post type among `markdown`, `plain text`, `jpeg`, `png`, `application`. 

Content text box will be activated only when `markdown` or `plain text` is selected. 

### Edit Post Page
[[https://github.com/sajjadhaiderrr/CMPUT404-Project/blob/master/doc/screenshot/createpost.PNG|alt=Login]]
This page is for editing post. User can select post type among `markdown`, `plain text`, `jpeg`, `png`, `application`. 

Content text box will be activated only when `markdown` or `plain text` is selected. 