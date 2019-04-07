## Endpoints List:
*[/author/{author_id}](#1)*<br>
*[/author/{author_id}/friends](#2)*<br>
*[/friendrequest](#3)*<br>
*[/author/{author1_id}/friends/{author2_id}](#4)*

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

### Endpoint: <a name="2">*/author/{author_id}/friends*</a>
##### Request
```
/author/{author_id}/friends:
    get:
      summary: Get friend list of a author
      tags:
        - friend
      parameters:
        - name: author_id
          in: path
          description: Author ID
          required: true
          schema:
            type: string
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  query:
                    type: string
                    example: friends
                  authors:
                    type: array
                    items:
                      type: string
                    example:
                      [
                        "http://host3/author/de305d54-75b4-431b-adb2-eb6b9e546013",
                        "http://host2/author/ae345d54-75b4-431b-adb2-fb6b9e547891",
                      ]
    post:
      summary: Ask a service if anyone in the list is a friend
      tags:
        - friend
      parameters:
        - name: author_id
          in: path
          description: Author ID
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                query:
                  type: string
                  example: 'friends'
                author:
                  type: string
                  example: author_id
                authors:
                  type: array
                  items:
                    type: string
                  example: ['http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013', 'http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891']
      responses:
        '200':
          $ref: '#/components/responses/IfFriendsResponse'
```
##### Response
```
IfFriendsResponse:
      description: OK
      content:
        application/json:
          schema:
            type: object
            properties:
              query:
                type: string
                example: 'friends'
              author:
                type: string
                example: author_id
              authors:
                type: array
                items:
                  type: string
                example: ['http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013', 'http://127.0.0.1:5454/author/ae345d54-75b4-431b-adb2-fb6b9e547891']

```
##### Example: GET [/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/friends](http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/friends)
```
HTTP 200 OK
Allow: GET, POST, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept
{
    "query": "friends",
    "authors": [
        "97a2c5a6-5079-4454-a6bf-de217ac07f3c",
        "1820ef5b-dac0-44d5-8572-68fb89e39771",
        "902f61fd-9513-49cf-9722-17d40230976d"
    ]
}
```
##### Example: POST [/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/friends](http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/friends)
```
REQUEST:
{
	"query": "friends",
	"author": "7afa94d2-0e2f-41b4-947e-7fa46a91375b",
	"authors":["902f61fd-9513-49cf-9722-17d40230976d"]
}
RESPONSE:
{
	"query": "friends",
	"author": "7afa94d2-0e2f-41b4-947e-7fa46a91375b",
	"authors":["902f61fd-9513-49cf-9722-17d40230976d"]
}

```

---

### Endpoint: <a name="3">*/friendrequest*</a>
##### Request
```
/friendrequest:
    post:
      summary: Make a friend request
      tags:
        - friend
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                query:
                  type: string
                  example: 'friendrequest'
                author:
                  type: object
                  properties:
                    id:
                      type: string
                      example: 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013'
                    host:
                      type: string
                      example: 'http://127.0.0.1:5454'
                    displayName:
                      type: string
                      example: 'Greg Johnson'
                    url:
                      type: string
                      example: 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e546013'
                friend:
                  type: object
                  properties:
                    id:
                      type: string
                      example: 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281'
                    host:
                      type: string
                      example: 'http://127.0.0.1:5454'
                    displayName:
                      type: string
                      example: 'Lara Croft'
                    url:
                      type: string
                      example: 'http://127.0.0.1:5454/author/de305d54-75b4-431b-adb2-eb6b9e637281'
      responses:
        '200':
          $ref: '#/components/responses/MakeFriendRequestResponse'
```
##### Response
```
MakeFriendRequestResponse:
      description: Make friend request response
      content:
        application/json:
          schema:
            type: object
            properties:
              query:
                type: string
                example: 'friendrequest'
              success:
                type: boolean
              message:
                type: string
                example: 'Friend request sent'
```
##### Example: POST [/friendrequest (*Include **Authorization** header with user:password")](http://conet-socialdistribution.herokuapp.com/friendrequest)
```
REQUEST:
{
    "author":{
      "id": "5267fe13-a757-4c94-896d-1e552257e32d",
      "host": "http://socialdist2.herokuapp.com",
      "displayName": "User From Remote 1",
      "url": "http://socialdist2.herokuapp.com/author/5267fe13-a757-4c94-896d-1e552257e32d"
    },
    "friend":{
      "id": "7afa94d2-0e2f-41b4-947e-7fa46a91375b",
      "host": "http://conet-socialdistribution.herokuapp.com",
      "displayName": "Andoryu",
      "url": "http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b"
    }
}

RESPONSE:
{
      "query": "friendrequest", 
      "message": "Your friend request is sent successfully.", 
      "success": true
}
```

---

### Endpoint: <a name="4">*/author/{author1_id}/friends/{author2_id}*</a>
##### Request
```
/author/{author1_id}/friends/{author2_id}:
    get:
      summary: Ask if 2 authors are friends
      description: |
        STRIP the `http://` and `https://` from the URI in the restful query
        If you need a template (optional): `GET http://service/author/<authorid1>/friends/<service2>/author/<authorid2>`
        where `authorid1` = `de305d54-75b4-431b-adb2-eb6b9e546013` (actually `author` `http://service/author/de305d54-75b4-431b-adb2-eb6b9e546013` )
        where `authorid2` =
        `GET http://service/author/de305d54-75b4-431b-adb2-eb6b9e546013/friends/127.0.0.1%3A5454%2Fauthor%2Fae345d54-75b4-431b-adb2-fb6b9e547891`
        Please escape / of IDs with %2F e.g. urllib.parse.quote( "http://service/author/whatever" , safe='~()*!.\'')
      tags:
        - friend
      parameters:
        - name: author1_id
          in: path
          description: Author ID
          required: true
          schema:
            type: string
        - name: author2_id
          in: path
          description: Author ID
          required: true
          schema:
            type: string
```
##### Response
```
responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                type: object
                properties:
                  query:
                    type: string
                    example: friends
                  friends:
                    type: boolean
                    example: true
                  authors:
                    type: array
                    items:
                      type: string
                    example:
                      [
                        "http://host3/author/de305d54-75b4-431b-adb2-eb6b9e546013",
                        "http://host2/author/ae345d54-75b4-431b-adb2-fb6b9e547891",
                      ]
```
##### Example: GET [author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/friends/902f61fd-9513-49cf-9722-17d40230976d](http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/friends/902f61fd-9513-49cf-9722-17d40230976d)
```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "friends",
    "friends": true,
    "authors": [
        "http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b",
        "https://myblog-cool.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d"
    ]
}
```