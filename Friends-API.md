## Endpoints List:
*[/author/{author_id}/friends](#1)*<br>
*[/friendrequest](#2)*<br>
*[/author/{author1_id}/friends/{author2_id}](#3)*


## Endpoint: <a name="1">*/author/{author_id}/friends*</a>
### Request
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
### Response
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
### Example: GET /author/873de72f-7363-4cdc-b685-1754e9016f1b/friends
```
{
    "query": "friends",
    "authors": [
        "b8f360fe-e5fc-4935-a9b6-1725068437ab"
    ]
}
```
### Example: POST /author/873de72f-7363-4cdc-b685-1754e9016f1b/friends
```
REQUEST:
{
	"query": "friends"
	"author": 873de72f-7363-4cdc-b685-1754e9016f1b
	"authors":["http://127.0.0.1:8000/author/b8f360fe-e5fc-4935-a9b6-1725068437ab"]
}
RESPONSE:
{
	"query": "friends"
	"author": 873de72f-7363-4cdc-b685-1754e9016f1b
	"authors":["http://127.0.0.1:8000/author/b8f360fe-e5fc-4935-a9b6-1725068437ab"]
}

```

## Endpoint: <a name="2">*/friendrequest*</a>
### Request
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
### Response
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
### Example: POST /friendrequest (*Include **Authorization** header with user:password")
```
REQUEST:
{"author":{
      "id": "http://127.0.0.1:8000/author/873de72f-7363-4cdc-b685-1754e9016f1b",
      "host": "http://127.0.0.1:8000",
      "displayName": "sdasdd",
      "url": "http://127.0.0.1:8000/author/873de72f-7363-4cdc-b685-1754e9016f1b"
},
"friend":{
      "id": "http://127.0.0.1:8000/author/b8f360fe-e5fc-4935-a9b6-1725068437ab",
      "host": "http://127.0.0.1:8000",
      "displayName": "d",
      "url": "http://127.0.0.1:8000/author/b8f360fe-e5fc-4935-a9b6-1725068437ab"
}}

RESPONSE:
{
      "query": "friendrequest", 
      "message": "Your friend request is sent successfully.", 
      "success": true
}
```
## Endpoint: <a name="3">*/author/{author1_id}/friends/{author2_id}*</a>
### Request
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
### Response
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
### Example: GET /author/873de72f-7363-4cdc-b685-1754e9016f1b/friends/b8f360fe-e5fc-4935-a9b6-1725068437ab
```
{
    "query": "friends",
    "friends": true,
    "authors": [
        "http://127.0.0.1:8000/author/873de72f-7363-4cdc-b685-1754e9016f1b",
        "http://127.0.0.1:8000/author/b8f360fe-e5fc-4935-a9b6-1725068437ab"
    ]
}
```