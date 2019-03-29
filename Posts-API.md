## Endpoints List:
*[/posts](#1)*<br>
*[/posts/{post_id}](#2)*<br>
*[/author/posts](#3)*<br>
*[/author/{author_id}/posts](#4)*
## Endpoint: <a name="1">*/posts*</a>
### Request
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
### Response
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
### Example: GET /posts/?page=1&size=1
```
{
    "query": "getPosts",
    "count": 3,
    "size": 1,
    "next": "http://127.0.0.1:8000/posts?page=2&size=1",
    "previous": null,
    "posts": [
        {
            "postid": "2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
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
            "title": "123",
            "source": "http://127.0.0.1:8000/posts/2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
            "origin": "http://127.0.0.1:8000/posts/2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
            "description": "123",
            "contentType": "text/plain",
            "published": "2019-03-27T14:21:55.021876-06:00",
            "content": "123",
            "visibility": "PUBLIC",
            "visibleTo": "",
            "unlisted": false,
            "commentslist": [
                {
                    "commentid": "f561f2a3-9253-4f9d-937f-f0a88a02e2db",
                    "author": "873de72f-7363-4cdc-b685-1754e9016f1b",
                    "post": "2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
                    "comment": "123",
                    "contentType": "text/plain",
                    "published": "2019-03-27T14:23:14.349468-06:00"
                },
                {
                    "commentid": "08d8226f-7df3-4ced-890f-feefbbb1c37f",
                    "author": "873de72f-7363-4cdc-b685-1754e9016f1b",
                    "post": "2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
                    "comment": "saddasd",
                    "contentType": "text/plain",
                    "published": "2019-03-27T14:23:25.705997-06:00"
                }
            ]
        }
    ]
}
```
## Endpoint: <a name="2">*/posts/{post_id}*</a>
### Request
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
### Response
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
### Example: GET /posts/2a67f3c3-c4b8-4a66-97a2-8662f7be8420
```
{
    "query": "getPost",
    "post": {
        "postid": "2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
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
        "title": "123",
        "source": "http://127.0.0.1:8000/posts/2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
        "origin": "http://127.0.0.1:8000/posts/2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
        "description": "123",
        "contentType": "text/plain",
        "published": "2019-03-27T14:21:55.021876-06:00",
        "content": "123",
        "visibility": "PUBLIC",
        "visibleTo": "",
        "unlisted": false,
        "commentslist": [
            {
                "commentid": "f561f2a3-9253-4f9d-937f-f0a88a02e2db",
                "author": "873de72f-7363-4cdc-b685-1754e9016f1b",
                "post": "2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
                "comment": "123",
                "contentType": "text/plain",
                "published": "2019-03-27T14:23:14.349468-06:00"
            },
            {
                "commentid": "08d8226f-7df3-4ced-890f-feefbbb1c37f",
                "author": "873de72f-7363-4cdc-b685-1754e9016f1b",
                "post": "2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
                "comment": "saddasd",
                "contentType": "text/plain",
                "published": "2019-03-27T14:23:25.705997-06:00"
            }
        ]
    }
}
```
## Endpoint: <a name="3">*/author/posts*</a>
### Request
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
### Response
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
### Example: GET /author/posts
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
## Endpoint: <a name="3">*/author/{author_id}/posts*</a>
### Request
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
### Response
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
### Example: GET /author/873de72f-7363-4cdc-b685-1754e9016f1b/posts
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