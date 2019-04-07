## Endpoints List:
*[/author/{author_id}](#1)*<br>
*[/author/{author_id}/posts](#2)*<br>
---
### Endpoint: <a name="1">*/author/{author_id}*</a>
##### Request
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
##### Response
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
##### Example: `GET` [/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b](http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b)
```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept
{
    "query": "author",
    "id": "7afa94d2-0e2f-41b4-947e-7fa46a91375b",
    "email": "",
    "bio": "None",
    "host": "http://conet-socialdistribution.herokuapp.com",
    "first_name": "",
    "last_name": "",
    "displayName": "Andoryu",
    "url": "http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b",
    "github": "https://github.com/AndoryuGuo",
    "friends": [
        {
            "id": "97a2c5a6-5079-4454-a6bf-de217ac07f3c",
            "email": "hnkhan@ualberta.ca",
            "bio": "None",
            "host": "http://conet-socialdistribution.herokuapp.com",
            "first_name": "Hussain",
            "last_name": "Khan",
            "displayName": "hnkhan99",
            "url": "http://conet-socialdistribution.herokuapp.com/author/97a2c5a6-5079-4454-a6bf-de217ac07f3c",
            "github": "https://github.com/hnkhan"
        },
        {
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
        {
            "id": "902f61fd-9513-49cf-9722-17d40230976d",
            "email": "",
            "bio": "None",
            "host": "https://myblog-cool.herokuapp.com",
            "first_name": "",
            "last_name": "",
            "displayName": "Jackson2",
            "url": "https://myblog-cool.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d",
            "github": null
        }
    ]
}
```

---

### Endpoint: <a name="2">*/author/{author_id}/posts*</a>
```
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