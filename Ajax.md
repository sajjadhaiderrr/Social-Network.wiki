# Usage of Ajax
Ajax is used almost everywhere in our project. The identity of current user (the user who initiated the request) will be identified by a header `x-request-user-id: request_user_id`. `request_user_id` will be declared as long as the page is loaded, by `request.user.id`.

In order to determine which host we should send request, we append a parameter `host` to the url that has possibility the content are from remote server. For example, when viewing home page, current user is intending to check another author's profile. Then the url he/she is directing to is `http://our-host.com/author/user-be-viewed-id/info/?host=host-user-be-viewed-located`. Therefore, when back end receive this url, the host that content comes from is identified. And this information will be given to front-end when rendering the profile page. Then, the front end can send required requests to the host given by back end, which is the host where content should be got.

#### Here is an example:
When I am on my home page: `http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/`.

I decide to see another user's profile, and the profile link is: `http://conet-socialdistribution.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d/info/?host=https://myblog-cool.herokuapp.com/`.

The back end get the author's id `902f61fd-9513-49cf-9722-17d40230976d`, the host this user is located `https://myblog-cool.herokuapp.com/`. Then the back end will looks for the Node object with host `https://myblog-cool.herokuapp.com/`, and get the username and password of that node object.

Then, back end will send `current_user_id`, `user_be_viewed_id`, and remote information to the front end when rendering. 

In the end, front end receives everything back end passed. And send required requests to `https://myblog-cool.herokuapp.com/` to get information we need.


In front end, the following APIs are sent via `XMLHTTPRequest`:
* [`GET /author/{author_id}/friends`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#1)
* [`GET /author/posts`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#1)
* [`GET /author/{author_id}/madepost`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#3)
* [`GET /author/{author_id}/follower`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#1)
* [`GET /author/{author_id}/following`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Helper-APIs#2)
* [`GET /friendrequest`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#2)
* [`GET /posts/{post_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#2)
* `GET /posts/view/github`
* [`POST /friendrequest`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Friend-relations-API#2)

The following APIs are sent via `fetch`:
* [`POST /posts/{post_id}/comments`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Comments-API#1)
* [`PUT /posts/{post_id}`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#endpoint-authorposts)
* [`POST /author/posts`](https://github.com/sajjadhaiderrr/CMPUT404-Project/wiki/Posts-API#endpoint-authorposts)

### XMLHttpRequest() POST function:
Since we only send `POST` request to our own server when we are using `XMLHttpRequest()`, we have only header `x-csrftoken` to authenticate current user. 
```javascript
// function to send JSON Http post request
function sendJSONHTTPPost(url, objects, callback, remote={}) {
    var xhr = new XMLHttpRequest();
    xhr.onreadystatechange = function () {
        if (xhr.readyState == 4) {
            try {
                callback(xhr.response);
            }
            catch (e) {
                console.log('XHR Error: ' + e.name);
            }
        }
    };
    if (xhr.overrideMimeType) {
        xhr.overrideMimeType("application/json");
    }
    xhr.open("POST", url);
    xhr.setRequestHeader("Content-Type", "application/json");
    xhr.setRequestHeader("Accept", "application/json");
    xhr.setRequestHeader("x-csrftoken", csrf_token);    // csrf_token is global. Initiated as long as each page is loaded.
    xhr.send(JSON.stringify(objects));
}
```

### XMLHttpRequest() GET Function

```javascript
function sendJSONHTTPGet(url, objects, callback, remote={}) {
    var xhr = new XMLHttpRequest();
    xhr.onreadystatechange = function () {
        if (xhr.readyState == 4) {
            if (xhr.status == 200) {
                callback(xhr.response);
            }

        }
    };
    if (xhr.overrideMimeType) {
        xhr.overrideMimeType("application/json");
    }
    xhr.open("GET", url);
    xhr.setRequestHeader("Content-Type", "application/json");
    xhr.setRequestHeader("Accept", "application/json");
    
    // if remote is an empty onject. We know it's a local server reqeust. Use x-csrf-token
    // Else, it's a remote request. Use Authorization
    if (Object.keys(remote).length === 0 && remote.constructor === Object) {
        xhr.setRequestHeader("x-csrftoken", csrf_token);
    } else {
        xhr.setRequestHeader("Authorization", "Basic " + btoa(remote.username + ":" + remote.password));
    }
    
    // try to set x-request-user-id header.
    try{
        xhr.setRequestHeader("x-request-user-id", request_user_id);
    }catch{
        console.log("no");
    }
    xhr.send(JSON.stringify(objects));
}
```
### Fetch POST function:
This is an example of accepting a friendrequest via fetch
```javascript
fetch(url, {
        method: "POST",
        mode: "cors",
        credentials: "same-origin",
        headers: {
            "x-csrftoken": csrf_token,
            "Content-Type": "application/json"
        },
        body: JSON.stringify(sendObjcet),
}).then(res=>{
        if (res.status == 200)
            fetchGetRequest('/notification')
            .then(res=>window.location.reload(true));
        else
            return res.json();
}).then(data=>alert(data['message']));

```
### Fetch GET function:
```javascript
This is an example how does the normal GET request is sent via fetch
fetch(url, {
        method: "GET",
        mode: "cors",
        credentials: "same-origin",
        headers: {
            "Accept": "application/json"
        }
});
```
### Fetch DELETE function:
This is an example of a post being deleted via fetch
```javascript
fetch(url, {
    method: "DELETE",
    mode: "cors",
    cache: "no-cache",
    credentials: "same-origin",
    headers: {
        "x-csrftoken": csrf_token
    },
    redirect: "follow",
    referrer: "no-referrer",
})
.then(response => {
  if (response.status === 204)  {
    window.location.reload(true);
  }
  else
  {
    alert(response.status);
  }
});
```
### Fetch PUT function
This is an example of editing user profile via fetch
```javascript
fetch(url, {
        method: "PUT",
        mode: "cors",
        credentials: "same-origin",
        headers: {
            "Content-Type": "application/json",
            "x-csrftoken": csrf_token,
        },
        body: JSON.stringify(profileInfo),
    }).then(res => {
        if(res.status == 400)
            console.log("input data is invalid");
        else
            window.location.reload(true);
});
```
***



# Ajax in each page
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
    * We send this `POST` request to our own server, in order to check if the `user_being_viewed` is stored in our local database or not. If not, another `POST` request will sent through back-end to the server `user_being_viewed` is located.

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