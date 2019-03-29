## Endpoints List:
*[/author/{author_id}](#1)*<br>
## Endpoint: <a name="1">*/author/{author_id}*</a>
### Request
```
/author/{author_id}:
    get:
      summary: Get a author's profile
      tags: 
        - author
      parameters:
        - name: author_id
          in: path
          description: Author ID
          required: true
          schema:
            type: string
      responses:
        '200':
          description: OK
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ExtendAuthorModel'
```
### Response
```
ExtendAuthorModel:
      allOf:
        - $ref: "#/components/schemas/Author"
        - type: object
          properties:
            friends:
              type: array
              items:
                $ref: "#/components/schemas/Author"
Author:
      description: An author
      type: object
      properties:
        id:
          type: string
          description: ID of the author
          example: "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013"
        email:
          type: string
          description: Email
          example: 'lara@lara.com'
        bio:
          type: string
          description: Author bio
          example: 'Hi, I am lara'
        host:
          type: string
          description: Home host of the author
          example: "http://127.0.0.1:5454"
        firstName:
          type: string
          description: First name
          example: Lara
        lastName:
          type: string
          description: Last name
          example: Smith
        displayName:
          type: string
          description: The display name of the author
          example: "Greg Johnson"
        url:
          type: string
          description: Url to the author's profile
          example: "http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013"
        github:
          type: string
          description: HATEOS url for Github API
          example: "http://github.com/gjohnson"
```
### Example: GET /author/873de72f-7363-4cdc-b685-1754e9016f1b
```
{
    "query": "author",
    "id": "873de72f-7363-4cdc-b685-1754e9016f1b",
    "email": "a@gmail.com",
    "bio": "None",
    "host": "http://127.0.0.1:8000",
    "first_name": "a",
    "last_name": "a",
    "displayName": "sdasdd",
    "url": "http://127.0.0.1:8000/author/873de72f-7363-4cdc-b685-1754e9016f1b",
    "github": "https://test@github.com",
    "friends": []
}
```