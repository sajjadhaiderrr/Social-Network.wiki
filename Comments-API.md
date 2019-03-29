## Endpoints List:
*[/posts/{post_id}/comments](#1)*<br>
## Endpoint: <a name="1">*/posts/{post_id}/comments*</a>
### Request
```
/posts/{post_id}/comments:
    get:
      summary: Get comments of a post
      tags:
        - comment
      parameters:
        - name: post_id
          in: path
          description: Post ID
          schema:
            type: string
          required: true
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
        200:
          $ref: "#/components/responses/GetCommentsResponse"
    post:
      summary: Add a comment to a post
      tags:
        - comment
      parameters:
        - name: post_id
          in: path
          description: Post ID
          schema:
            type: string
          required: true
      requestBody:
        description: Comment properties
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                comment:
                  type: string
                  example: 'my comment'
                contentType:
                  type: string
                  example: 'text/plain'
      responses:
        "200":
          $ref: "#/components/responses/CreateCommentResponse"
        "403":
          $ref: "#/components/responses/CreateCommentResponse403"
```
### Response
```
GetCommentsResponse:
      description: Get comments response
      content:
        application/json:
          schema:
            type: object
            properties:
              query:
                type: string
                example: "comments"
              count:
                type: integer
                description: Number of comments
                example: 1023
              size:
                type: integer
                description: Comments size
                example: 50
              next:
                type: string
                description: Next page url
                example: "http://service/posts/{post_id}/comments?page=5"
              previous:
                type: string
                description: Previous page url
                example: "http://service/posts/{post_id}/comments?page=3"
              comments:
                $ref: "#/components/schemas/ArrayOfComments"
CreateCommentResponse:
      description: Create comment response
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
              query: addComment
              type: true
              message: Comment added
CreateCommentResponse403:
      description: Fail to create comment response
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
              query: addComment
              type: false
              message: Comment not allowed
```
### Example: GET /posts/2a67f3c3-c4b8-4a66-97a2-8662f7be8420/comments?size=1&page=1
```
{
    "query": "getComments",
    "count": 2,
    "size": 1,
    "next": "http://127.0.0.1:8000/posts/2a67f3c3-c4b8-4a66-97a2-8662f7be8420/comments?page=2&size=1",
    "previous": null,
    "comments": [
        {
            "commentid": "f561f2a3-9253-4f9d-937f-f0a88a02e2db",
            "author": "873de72f-7363-4cdc-b685-1754e9016f1b",
            "post": "2a67f3c3-c4b8-4a66-97a2-8662f7be8420",
            "comment": "123",
            "contentType": "text/plain",
            "published": "2019-03-27T14:23:14.349468-06:00"
        }
    ]
}
```
### Example: POST /posts/2a67f3c3-c4b8-4a66-97a2-8662f7be8420/comments
```
REQUEST:
{
    "comment": "test",
    "contentType": "text/plain"
}

RESPONSE:
{
    "query": "addComment",
    "type": true,
    "message": "Successfully added comment."
}
```