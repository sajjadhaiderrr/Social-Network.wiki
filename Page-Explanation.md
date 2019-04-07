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
* Search other user on local server based on `display name`.
* Logout.