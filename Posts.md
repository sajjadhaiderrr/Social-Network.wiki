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