## Endpoints List:
*[/posts](#1)*<br>
*[/posts/{post_id}](#2)*<br>
*[/author/posts](#3)*<br>
*[/author/{author_id}/posts](#4)*
## Endpoint: <a name="1">`/posts`</a>

`GET`: Get a list of public posts on local server

<details><summary>Request</summary>
<p>

```
/posts:
    get:
      summary: All posts marked as public on the server
      tags:
        - post
      parameters:
        - in: query
          name: page
          description: page number
          schema:
            type: integer
        - in: query
          name: size
          description: size limit
          schema:
            type: integer
      responses:
        "200":
          $ref: "#/components/responses/GetPostsResponse"
```

</p>
</details>
<details><summary>Response</summary>
<p>

```
GetPostsResponse:
      description: Get posts response
      content:
        application/json:
          schema:
            type: object
            properties:
              query:
                type: string
                example: posts
              count:
                type: integer
                description: Number of posts
                example: 1023
              size:
                type: integer
                description: Page size
                example: 50
              next:
                type: string
                description: Next page url
                example: "http://service/author/posts?page=5"
              previous:
                type: string
                description: Previous page url
                example: " http://service/author/posts?page=3"
              posts:
                $ref: "#/components/schemas/ArrayOfPosts"
```

</p>
</details>
<details><summary>Example GET</summary>
<p>

`GET` [/posts (need to login)](http://conet-socialdistribution.herokuapp.com/posts)

Accounts for testing:

`username`: Dorrryu

`password`: !@#$%^&*

```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "getPosts",
    "count": 2,
    "size": null,
    "next": null,
    "previous": null,
    "posts": [
        {
            "id": "b65e54f5-53c6-4382-bd2e-296b7c1cf4e4",
            "author": {
                "id": "1820ef5b-dac0-44d5-8572-68fb89e39771",
                "email": "sajjad@gmail.com",
                "bio": "None",
                "host": "http://conet-socialdistribution.herokuapp.com",
                "first_name": "Sajjad",
                "last_name": "Haider",
                "displayName": "Sajjad",
                "url": "http://conet-socialdistribution.herokuapp.com/author/1820ef5b-dac0-44d5-8572-68fb89e39771",
                "github": "https://github.com/sajjadhaiderrr"
            },
            "title": "Public Markdown",
            "source": "http://conet-socialdistribution.herokuapp.com/posts/b65e54f5-53c6-4382-bd2e-296b7c1cf4e4",
            "origin": "http://conet-socialdistribution.herokuapp.com/posts/b65e54f5-53c6-4382-bd2e-296b7c1cf4e4",
            "description": "markdown",
            "contentType": "text/markdown",
            "published": "2019-04-03T16:27:40.187448-06:00",
            "content": "#### Big\n## small",
            "visibility": "PUBLIC",
            "visibleTo": "",
            "unlisted": false,
            "comments": [
                {
                    "id": "9faa47c9-1f6d-43f0-84d6-8ef3b6b7885d",
                    "post": "b65e54f5-53c6-4382-bd2e-296b7c1cf4e4",
                    "author": {
                        "id": "5267fe13-a757-4c94-896d-1e552257e32d",
                        "email": "",
                        "bio": "None",
                        "host": "http://socialdist2.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "User From Remote 1",
                        "url": "http://socialdist2.herokuapp.com/author/5267fe13-a757-4c94-896d-1e552257e32d",
                        "github": ""
                    },
                    "comment": "Comment from remote",
                    "contentType": "text/plain",
                    "published": "2019-04-03T16:31:02.648145-06:00"
                }
            ],
            "categories": ""
        },
        {
            "id": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
            "author": {
                "id": "7afa94d2-0e2f-41b4-947e-7fa46a91375b",
                "email": "",
                "bio": "None",
                "host": "http://conet-socialdistribution.herokuapp.com",
                "first_name": "",
                "last_name": "",
                "displayName": "Andoryu",
                "url": "http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b",
                "github": "https://github.com/AndoryuGuo"
            },
            "title": "Post for terrence",
            "source": "http://conet-socialdistribution.herokuapp.com/posts/93fc5481-2ba2-404b-ac2f-567f92dfc855",
            "origin": "http://conet-socialdistribution.herokuapp.com/posts/93fc5481-2ba2-404b-ac2f-567f92dfc855",
            "description": "test",
            "contentType": "text/plain",
            "published": "2019-04-05T19:22:09.538114-06:00",
            "content": "this is a test",
            "visibility": "PUBLIC",
            "visibleTo": "",
            "unlisted": false,
            "comments": [
                {
                    "id": "f0a55fd3-1550-4c53-b07b-78af55aa737e",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
                    "author": {
                        "id": "5267fe13-a757-4c94-896d-1e552257e32d",
                        "email": "",
                        "bio": "None",
                        "host": "http://socialdist2.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "User From Remote 1",
                        "url": "http://socialdist2.herokuapp.com/author/5267fe13-a757-4c94-896d-1e552257e32d",
                        "github": ""
                    },
                    "comment": "test",
                    "contentType": "text/plain",
                    "published": "2019-04-06T14:13:18.812136-06:00"
                },
                {
                    "id": "378deb43-79a1-476e-9584-384226f374e4",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
                    "author": {
                        "id": "5267fe13-a757-4c94-896d-1e552257e32d",
                        "email": "",
                        "bio": "None",
                        "host": "http://socialdist2.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "User From Remote 1",
                        "url": "http://socialdist2.herokuapp.com/author/5267fe13-a757-4c94-896d-1e552257e32d",
                        "github": ""
                    },
                    "comment": "test from remote",
                    "contentType": "text/plain",
                    "published": "2019-04-06T13:50:33.944020-06:00"
                },
                {
                    "id": "d15a79e6-c6d1-411b-8b52-203463279496",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
                    "author": {
                        "id": "902f61fd-9513-49cf-9722-17d40230976d",
                        "email": "",
                        "bio": "None",
                        "host": "https://myblog-cool.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "Jackson2",
                        "url": "https://myblog-cool.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d",
                        "github": null
                    },
                    "comment": "hi again",
                    "contentType": "text/plain",
                    "published": "2019-04-06T13:27:25.835336-06:00"
                },
                {
                    "id": "80badac4-a6bc-49d2-9bcd-9849ca80b176",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
                    "author": {
                        "id": "902f61fd-9513-49cf-9722-17d40230976d",
                        "email": "",
                        "bio": "None",
                        "host": "https://myblog-cool.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "Jackson2",
                        "url": "https://myblog-cool.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d",
                        "github": null
                    },
                    "comment": "Hi! This is from Jackson!!!",
                    "contentType": "text/plain",
                    "published": "2019-04-05T22:05:32.523756-06:00"
                }
            ],
            "categories": "test"
        }
    ]
}
```

</p>
</details>

---

## Endpoint: <a name="2">`/posts/{post_id}`</a>

`GET`: Get a single post

`PUT`: Edit a single post

`DELETE`: Delete a post

<details><summary>Request</summary>
<p>

```
/posts/{post_id}:
    get:
      summary: Get a single post
      description: Access to a single post with id = `post_id`
      tags:
        - post
      parameters:
        - name: post_id
          in: path
          description: Post ID
          schema:
            type: string
          required: true
      responses:
        "200":
          $ref: "#/components/responses/GetOnePostResponse"
```

</p>
</details>

<details><summary>Response</summary>
<p>

```
GetOnePostResponse:
      description: Get a single post response
      content:
        application/json:
          schema:
            type: object
            properties:
              query:
                type: string
                example: "getPost"
              post:
                $ref: "#/components/schemas/Post"
```

</p>
</details>

<details><summary>Example GET</summary>
<p>


`GET` [/posts/b65e54f5-53c6-4382-bd2e-296b7c1cf4e4 (Need to login)](http://conet-socialdistribution.herokuapp.com/posts/b65e54f5-53c6-4382-bd2e-296b7c1cf4e4)

Accounts for testing:

`username`: Dorrryu

`password`: !@#$%^&*

```
HTTP 200 OK
Allow: GET, PUT, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "id": "b65e54f5-53c6-4382-bd2e-296b7c1cf4e4",
    "author": {
        "id": "1820ef5b-dac0-44d5-8572-68fb89e39771",
        "email": "sajjad@gmail.com",
        "bio": "None",
        "host": "http://conet-socialdistribution.herokuapp.com",
        "first_name": "Sajjad",
        "last_name": "Haider",
        "displayName": "Sajjad",
        "url": "http://conet-socialdistribution.herokuapp.com/author/1820ef5b-dac0-44d5-8572-68fb89e39771",
        "github": "https://github.com/sajjadhaiderrr"
    },
    "title": "Public Markdown",
    "source": "http://conet-socialdistribution.herokuapp.com/posts/b65e54f5-53c6-4382-bd2e-296b7c1cf4e4",
    "origin": "http://conet-socialdistribution.herokuapp.com/posts/b65e54f5-53c6-4382-bd2e-296b7c1cf4e4",
    "description": "markdown",
    "contentType": "text/markdown",
    "published": "2019-04-03T16:27:40.187448-06:00",
    "content": "#### Big\n## small",
    "visibility": "PUBLIC",
    "visibleTo": "",
    "unlisted": false,
    "comments": [
        {
            "id": "9faa47c9-1f6d-43f0-84d6-8ef3b6b7885d",
            "post": "b65e54f5-53c6-4382-bd2e-296b7c1cf4e4",
            "author": {
                "id": "5267fe13-a757-4c94-896d-1e552257e32d",
                "email": "",
                "bio": "None",
                "host": "http://socialdist2.herokuapp.com",
                "first_name": "",
                "last_name": "",
                "displayName": "User From Remote 1",
                "url": "http://socialdist2.herokuapp.com/author/5267fe13-a757-4c94-896d-1e552257e32d",
                "github": ""
            },
            "comment": "Comment from remote",
            "contentType": "text/plain",
            "published": "2019-04-03T16:31:02.648145-06:00"
        }
    ],
    "categories": ""
}
```

</p>
</details>
<details><summary>Example PUT</summary>
<p>

`PUT` [posts/029fcb3e-cecb-4795-8a39-ba4887de67c4 (Need to login)](http://conet-socialdistribution.herokuapp.com/posts/029fcb3e-cecb-4795-8a39-ba4887de67c4)

Accounts for testing:

`username`: Dorrryu

`password`: !@#$%^&*

```
Request:
{
	"title": "This is an edit post",
	"description": "post",
	"categories": "post",
	"contentType": "text/plain",
	"content": "This is a post for testing",
	"visibility": "PUBLIC",
	"unlisted": false,
	"visibleTo": ""
}

Response:
HTTP 200 OK
Allow: GET, PUT, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

```

</p>
</details>

<details><summary>Example DELETE</summary>
<p>

`DELETE` [posts/029fcb3e-cecb-4795-8a39-ba4887de67c4 (Need to login)](http://conet-socialdistribution.herokuapp.com/posts/029fcb3e-cecb-4795-8a39-ba4887de67c4)

Accounts for testing:

`username`: Dorrryu

`password`: !@#$%^&*

```
Response:
HTTP 200 OK
Allow: GET, PUT, DELETE, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

```

</p>
</details>


## Endpoint: <a name="3">`/author/posts`</a>

`GET`: Get posts that are visible to the currently authenticated user.

`POST`: Create a post to the currently authenticated user. And this will get validated by back-end server, to see if the request is sent by a local author. If not, post will get denied

<details><summary>Request</summary>
<p>

```
/author/posts:
    get:
      summary: Posts that are visible to the currently authenticated user
      tags:
        - post
      responses:
        "200":
          $ref: "#/components/responses/GetPostsResponse"

    post:
      summary: Create a post to the currently authenticated user
      tags:
        - post
      requestBody:
        description: Post properties
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                query:
                  type: string
                  required: true
                  example: createPost
                post:
                  $ref: "#/components/schemas/Post"
      responses:
        "200":
          $ref: "#/components/responses/CreatePostResponse"
```

</p>
</details>
<details><summary>Response</summary>
<p>

```
CreatePostResponse:
      description: Create post response
      content:
        application/json:
          schema:
            type: object
            properties:
              query:
                type: string
              success:
                type: boolean
              message:
                type: string
            example:
              query: createPost
              type: true
              message: Post created
GetPostsResponse:
      description: Get posts response
      content:
        application/json:
          schema:
            type: object
            properties:
              query:
                type: string
                example: posts
              count:
                type: integer
                description: Number of posts
                example: 1023
              size:
                type: integer
                description: Page size
                example: 50
              next:
                type: string
                description: Next page url
                example: "http://service/author/posts?page=5"
              previous:
                type: string
                description: Previous page url
                example: " http://service/author/posts?page=3"
              posts:
                $ref: "#/components/schemas/ArrayOfPosts"

```

</p>
</details>
<details><summary>Example GET</summary>
<p>

`GET` [/author/posts (Need to login)](http://conet-socialdistribution.herokuapp.com/author/posts)

Accounts for testing:
```
username: Dorrryu
password: !@#$%^&*
```
```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "posts",
    "count": 4,
    "size": 4,
    "previous": "None",
    "next": "http://conet-socialdistribution.herokuapp.com/author/posts?page=1",
    "posts": [
         {
            "id": "b9c7ecd5-8b15-4808-8040-dd2b12aabfac",
            "author": {
                "id": "7afa94d2-0e2f-41b4-947e-7fa46a91375b",
                "email": "",
                "bio": "None",
                "host": "http://conet-socialdistribution.herokuapp.com",
                "first_name": "",
                "last_name": "",
                "displayName": "Andoryu",
                "url": "http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b",
                "github": "https://github.com/AndoryuGuo"
            },
            "title": "Friend post",
            "source": "http://conet-socialdistribution.herokuapp.com/posts/b9c7ecd5-8b15-4808-8040-dd2b12aabfac",
            "origin": "http://conet-socialdistribution.herokuapp.com/posts/b9c7ecd5-8b15-4808-8040-dd2b12aabfac",
            "description": "test",
            "contentType": "text/plain",
            "published": "2019-04-05T23:44:00.543917-06:00",
            "content": "This is a friend post for testing",
            "visibility": "FRIENDS",
            "visibleTo": "",
            "unlisted": false,
            "comments": [
                {
                    "id": "4661a72d-0975-40db-b486-f0a9b59d9232",
                    "post": "b9c7ecd5-8b15-4808-8040-dd2b12aabfac",
                    "author": {
                        "id": "902f61fd-9513-49cf-9722-17d40230976d",
                        "email": "",
                        "bio": "None",
                        "host": "https://myblog-cool.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "Jackson2",
                        "url": "https://myblog-cool.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d",
                        "github": null
                    },
                    "comment": "hi again",
                    "contentType": "text/plain",
                    "published": "2019-04-06T13:26:00.415819-06:00"
                },
                {
                    "id": "8f5f13ed-cffc-4d1d-aead-8bb728220d87",
                    "post": "b9c7ecd5-8b15-4808-8040-dd2b12aabfac",
                    "author": {
                        "id": "902f61fd-9513-49cf-9722-17d40230976d",
                        "email": "",
                        "bio": "None",
                        "host": "https://myblog-cool.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "Jackson2",
                        "url": "https://myblog-cool.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d",
                        "github": null
                    },
                    "comment": "yes!!!",
                    "contentType": "text/plain",
                    "published": "2019-04-05T23:45:23.450816-06:00"
                },
                {
                    "id": "dfb1793c-d14d-4910-9124-ac832aa06d74",
                    "post": "b9c7ecd5-8b15-4808-8040-dd2b12aabfac",
                    "author": {
                        "id": "7afa94d2-0e2f-41b4-947e-7fa46a91375b",
                        "email": "",
                        "bio": "None",
                        "host": "http://conet-socialdistribution.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "Andoryu",
                        "url": "http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b",
                        "github": "https://github.com/AndoryuGuo"
                    },
                    "comment": "Can u see this?",
                    "contentType": "text/plain",
                    "published": "2019-04-05T23:44:18.959513-06:00"
                }
            ],
            "categories": "test"
        },
        {
            "id": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
            "author": {
                "id": "7afa94d2-0e2f-41b4-947e-7fa46a91375b",
                "email": "",
                "bio": "None",
                "host": "http://conet-socialdistribution.herokuapp.com",
                "first_name": "",
                "last_name": "",
                "displayName": "Andoryu",
                "url": "http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b",
                "github": "https://github.com/AndoryuGuo"
            },
            "title": "Post for terrence",
            "source": "http://conet-socialdistribution.herokuapp.com/posts/93fc5481-2ba2-404b-ac2f-567f92dfc855",
            "origin": "http://conet-socialdistribution.herokuapp.com/posts/93fc5481-2ba2-404b-ac2f-567f92dfc855",
            "description": "test",
            "contentType": "text/plain",
            "published": "2019-04-05T19:22:09.538114-06:00",
            "content": "this is a test",
            "visibility": "PUBLIC",
            "visibleTo": "",
            "unlisted": false,
            "comments": [
                {
                    "id": "f0a55fd3-1550-4c53-b07b-78af55aa737e",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
                    "author": {
                        "id": "5267fe13-a757-4c94-896d-1e552257e32d",
                        "email": "",
                        "bio": "None",
                        "host": "http://socialdist2.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "User From Remote 1",
                        "url": "http://socialdist2.herokuapp.com/author/5267fe13-a757-4c94-896d-1e552257e32d",
                        "github": ""
                    },
                    "comment": "test",
                    "contentType": "text/plain",
                    "published": "2019-04-06T14:13:18.812136-06:00"
                },
                {
                    "id": "378deb43-79a1-476e-9584-384226f374e4",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
                    "author": {
                        "id": "5267fe13-a757-4c94-896d-1e552257e32d",
                        "email": "",
                        "bio": "None",
                        "host": "http://socialdist2.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "User From Remote 1",
                        "url": "http://socialdist2.herokuapp.com/author/5267fe13-a757-4c94-896d-1e552257e32d",
                        "github": ""
                    },
                    "comment": "test from remote",
                    "contentType": "text/plain",
                    "published": "2019-04-06T13:50:33.944020-06:00"
                },
                {
                    "id": "d15a79e6-c6d1-411b-8b52-203463279496",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
                    "author": {
                        "id": "902f61fd-9513-49cf-9722-17d40230976d",
                        "email": "",
                        "bio": "None",
                        "host": "https://myblog-cool.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "Jackson2",
                        "url": "https://myblog-cool.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d",
                        "github": null
                    },
                    "comment": "hi again",
                    "contentType": "text/plain",
                    "published": "2019-04-06T13:27:25.835336-06:00"
                },
                {
                    "id": "80badac4-a6bc-49d2-9bcd-9849ca80b176",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
                    "author": {
                        "id": "902f61fd-9513-49cf-9722-17d40230976d",
                        "email": "",
                        "bio": "None",
                        "host": "https://myblog-cool.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "Jackson2",
                        "url": "https://myblog-cool.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d",
                        "github": null
                    },
                    "comment": "Hi! This is from Jackson!!!",
                    "contentType": "text/plain",
                    "published": "2019-04-05T22:05:32.523756-06:00"
                }
            ],
            "categories": "test"
        },
        {
            "title": "4th Tianyi public post for remote",
            "source": "https://myblog-6.herokuapp.com/service/posts/cb959cc5-5875-43f5-b609-a15cf7db3d33",
            "origin": "https://myblog-6.herokuapp.com/service/posts/cb959cc5-5875-43f5-b609-a15cf7db3d33",
            "description": "4th Tianyi public post for remote",
            "contentType": "text/plain",
            "content": "4th Tianyi public post for remote",
            "author": {
                "id": "1143dfa2-257f-4a81-b430-45966108c5f0",
                "displayName": "4thTianyi",
                "url": "https://myblog-6.herokuapp.com/service/author/1143dfa2-257f-4a81-b430-45966108c5f0",
                "host": "https://myblog-6.herokuapp.com/",
                "github": null
            },
            "categories": "test",
            "count": 0,
            "size": 50,
            "next": "https://myblog-6.herokuapp.com/service/posts/cb959cc5-5875-43f5-b609-a15cf7db3d33/comments",
            "comments": [],
            "published": "2019-04-05T11:54:20.981554-06:00",
            "id": "cb959cc5-5875-43f5-b609-a15cf7db3d33",
            "visibility": "PUBLIC",
            "visibleTo": "null",
            "unlisted": false
        },
        {
            "id": "317c099a-dbfc-4b44-bb09-3259c8b4b399",
            "author": {
                "id": "1820ef5b-dac0-44d5-8572-68fb89e39771",
                "email": "sajjad@gmail.com",
                "bio": "None",
                "host": "http://conet-socialdistribution.herokuapp.com",
                "first_name": "Sajjad",
                "last_name": "Haider",
                "displayName": "Sajjad",
                "url": "http://conet-socialdistribution.herokuapp.com/author/1820ef5b-dac0-44d5-8572-68fb89e39771",
                "github": "https://github.com/sajjadhaiderrr"
            },
            "title": "FOAF",
            "source": "http://conet-socialdistribution.herokuapp.com/posts/317c099a-dbfc-4b44-bb09-3259c8b4b399",
            "origin": "http://conet-socialdistribution.herokuapp.com/posts/317c099a-dbfc-4b44-bb09-3259c8b4b399",
            "description": "FOAF",
            "contentType": "text/plain",
            "published": "2019-04-03T17:26:18.315765-06:00",
            "content": "if you a friend of my friend, you can see this",
            "visibility": "FOAF",
            "visibleTo": "",
            "unlisted": false,
            "comments": [
                {
                    "id": "608bf0ba-cb2e-4f9e-949b-d638436e896d",
                    "post": "317c099a-dbfc-4b44-bb09-3259c8b4b399",
                    "author": {
                        "id": "7afa94d2-0e2f-41b4-947e-7fa46a91375b",
                        "email": "",
                        "bio": "None",
                        "host": "http://conet-socialdistribution.herokuapp.com",
                        "first_name": "",
                        "last_name": "",
                        "displayName": "Andoryu",
                        "url": "http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b",
                        "github": "https://github.com/AndoryuGuo"
                    },
                    "comment": "hello",
                    "contentType": "text/plain",
                    "published": "2019-04-05T21:09:04.238907-06:00"
                }
            ],
            "categories": ""
        }
    ]
}

```

</p>
</details>
<details><summary>Example POST</summary>
<p>

`POST` [/author/posts (Need to login)](http://conet-socialdistribution.herokuapp.com/author/posts)

Accounts for testing:
```
username: Dorrryu
password: !@#$%^&*
```
```
REQUEST:
{
	"title": "This is a post",
	"description": "post",
	"categories": "post",
	"contentType": "text/plain",
	"content": " This is a post for testing",
	"visibility": "PUBLIC",
	"unlisted": false,
	"visibleTo": ""
}

RESPONSE:
{
	"query": "createPost",
	"type": "true",
	"message": "Post created"
}
```

</p>
</details>

## Endpoint: <a name="4">`/author/{author_id}/posts`</a>

`GET`: Get all publicly visible posts to current user.

<details><summary>Request</summary>
<p>

```
/author/{author_id}/posts:
    get:
      summary: Get all publicly visible posts to current user
      description: (all posts made by `author_id` visible to the currently authenticated user)
      tags:
        - post
      parameters:
        - name: author_id
          in: path
          description: Author ID
          required: true
          schema:
            type: string
      responses:
        "200":
          $ref: "#/components/responses/GetPostsResponse"
```

</p>
</details>
<details><summary>Response</summary>
<p>

```
GetPostsResponse:
      description: Get posts response
      content:
        application/json:
          schema:
            type: object
            properties:
              query:
                type: string
                example: posts
              count:
                type: integer
                description: Number of posts
                example: 1023
              size:
                type: integer
                description: Page size
                example: 50
              next:
                type: string
                description: Next page url
                example: "http://service/author/posts?page=5"
              previous:
                type: string
                description: Previous page url
                example: " http://service/author/posts?page=3"
              posts:
                $ref: "#/components/schemas/ArrayOfPosts"
```

</p>
</details>

<details><summary>Example GET</summary>
<p>

`GET` [/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/posts](http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/posts)

```
{
    "query": "posts",
    "count": 3,
    "size": 3,
    "previous": "None",
    "next": "None",
    "posts": [
        {
            "postid": "f80d0e79-de04-468a-8875-38181f8aee4b",
            "postauthor": {
                "id": "873de72f-7363-4cdc-b685-1754e9016f1b",
                "email": "a@gmail.com",
                "bio": "None",
                "host": "http://127.0.0.1:8000",
                "first_name": "a",
                "last_name": "a",
                "displayName": "sdasdd",
                "url": "http://127.0.0.1:8000/author/873de72f-7363-4cdc-b685-1754e9016f1b",
                "github": "https://test@github.com"
            },
            "title": "12412e",
            "source": "http://127.0.0.1:8000/posts/f80d0e79-de04-468a-8875-38181f8aee4b",
            "origin": "http://127.0.0.1:8000/posts/f80d0e79-de04-468a-8875-38181f8aee4b",
            "description": "12e1e2e",
            "contentType": "text/plain",
            "published": "2019-03-27T14:51:38.152749-06:00",
            "content": "21e2",
            "visibility": "PUBLIC",
            "visibleTo": "",
            "unlisted": false,
            "commentslist": []
        }, ...
```

</p>
</details>