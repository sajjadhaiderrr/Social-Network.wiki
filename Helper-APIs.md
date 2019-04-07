## Endpoints List:
*[/author/{author_id}/follower](#1)*<br>
*[/author/{author_id}/following](#2)*<br>
*[/author/{author_id}/madepost](#3)*<br>

## Endpoint: <a name="1">`/author/{author_id}/follower`</a>

`GET`: Get a list of users that are following given author.

<details><summary>Request</summary>
<p>

```
get:
      summary: Get a list of author's followers
      tags: 
        - followers
```

</p>
</details>
<details><summary>Response</summary>
<p>

```
response:
      summary: Get a list of author's followers
      tags: 
        - followers
        - type: object
            properties:
              friends:
                type: array
                items:
                  $ref: "#/components/schemas/FollowerList"
FollowerList:
      allOf:
        - type: object
          properties:
            query:
              type: string
              example: "follower"
            authors:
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

</p>
</details>
<details><summary>Example GET</summary>
<p>

`GET` [/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/follower (login required)](http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/follower)

Accounts for testing
```
username: Dorrryu
password:!@#$%^&*
```

```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "friends",
    "authors": [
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
        },
        {
            "id": "5267fe13-a757-4c94-896d-1e552257e32d",
            "email": "",
            "bio": "None",
            "host": "http://socialdist2.herokuapp.com",
            "first_name": "",
            "last_name": "",
            "displayName": "User From Remote 1",
            "url": "http://socialdist2.herokuapp.com/author/5267fe13-a757-4c94-896d-1e552257e32d",
            "github": ""
        }
    ]
}
```

</p>
</details>



## Endpoint: <a name="2">`/author/{author_id}/following`</a>

`GET`: Get a list of authors that current user is following

<details><summary>Request</summary>
<p>

```
get:
      summary: Get a list of authors that current user is following
      tags: 
        - following
```

</p>
</details>
<details><summary>Response</summary>
<p>

```
response:
      summary: Get a list of author's followers
      tags: 
        - following
        - type: object
            properties:
              friends:
                type: array
                items:
                  $ref: "#/components/schemas/FollowingList"
FollowingList:
      allOf:
        - type: object
          properties:
            query:
              type: string
              example: "follower"
            authors:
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

</p>
</details>
<details><summary>Example GET</summary>
<p>

`GET` [/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/following(login required)](http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/following)

Accounts for testing
```
username: Dorrryu
password:!@#$%^&*
```

```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
	"query": "following",
	"authors": [{
		"id": "97a2c5a6-5079-4454-a6bf-de217ac07f3c",
		"email": "hnkhan@ualberta.ca",
		"bio": "None",
		"host": "http://conet-socialdistribution.herokuapp.com",
		"first_name": "Hussain",
		"last_name": "Khan",
		"displayName": "hnkhan99",
		"url": "http://conet-socialdistribution.herokuapp.com/author/97a2c5a6-5079-4454-a6bf-de217ac07f3c",
		"github": "https://github.com/hnkhan"
	}, {
		"id": "1820ef5b-dac0-44d5-8572-68fb89e39771",
		"email": "sajjad@gmail.com",
		"bio": "None",
		"host": "http://conet-socialdistribution.herokuapp.com",
		"first_name": "Sajjad",
		"last_name": "Haider",
		"displayName": "Sajjad",
		"url": "http://conet-socialdistribution.herokuapp.com/author/1820ef5b-dac0-44d5-8572-68fb89e39771",
		"github": "https://github.com/sajjadhaiderrr"
	}, {
		"id": "902f61fd-9513-49cf-9722-17d40230976d",
		"email": "",
		"bio": "None",
		"host": "https://myblog-cool.herokuapp.com",
		"first_name": "",
		"last_name": "",
		"displayName": "Jackson2",
		"url": "https://myblog-cool.herokuapp.com/author/902f61fd-9513-49cf-9722-17d40230976d",
		"github": null
	}, {
		"id": "5267fe13-a757-4c94-896d-1e552257e32d",
		"email": "",
		"bio": "None",
		"host": "http://socialdist2.herokuapp.com",
		"first_name": "",
		"last_name": "",
		"displayName": "User From Remote 1",
		"url": "http://socialdist2.herokuapp.com/author/5267fe13-a757-4c94-896d-1e552257e32d",
		"github": ""
	}]
}
```

</p>
</details>

## Endpoint: <a name="3">`/author/{author_id}/madeposts`</a>

`GET`: Get a list of posts made by current user

<details><summary>Request</summary>
<p>

```
/author/{author_id}/madeposts:
    get:
      summary: Get a list of posts made by current user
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

`GET` [/author/873de72f-7363-4cdc-b685-1754e9016f1b/madeposts (login required)](http://conet-socialdistribution.herokuapp.com/author/7afa94d2-0e2f-41b4-947e-7fa46a91375b/madeposts)

Accounts for testing
```
username: Dorrryu
password:!@#$%^&*
```


```
HTTP 200 OK
Allow: GET, HEAD, OPTIONS
Content-Type: application/json
Vary: Accept

{
    "query": "madeposts",
    "posts": [
        {
            "id": "6fcad6a3-7287-41b3-9907-2ca62f7e14a4",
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
            "title": "SERVER ONLY POST",
            "source": "http://conet-socialdistribution.herokuapp.com/posts/6fcad6a3-7287-41b3-9907-2ca62f7e14a4",
            "origin": "http://conet-socialdistribution.herokuapp.com/posts/6fcad6a3-7287-41b3-9907-2ca62f7e14a4",
            "description": "test",
            "contentType": "text/plain",
            "published": "2019-04-05T23:46:15.904225-06:00",
            "content": "SERVER ONLY",
            "visibility": "SERVERONLY",
            "visibleTo": "",
            "unlisted": false,
            "comments": [],
            "categories": "test"
        },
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
                    "id": "69df2d80-26f6-49c3-9efd-5739ec873803",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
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
                    "comment": "post from api",
                    "contentType": "text/plain",
                    "published": "2019-04-06T19:59:36.589981-06:00"
                },
                {
                    "id": "58561ca9-a1b4-45fa-8681-7e777b679e1c",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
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
                    "comment": "still a test",
                    "contentType": "text/plain",
                    "published": "2019-04-06T19:55:47.741468-06:00"
                },
                {
                    "id": "5123bb02-96c2-4adf-ac43-47bc6d1d6e46",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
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
                    "comment": "This is also a test",
                    "contentType": "text/plain",
                    "published": "2019-04-06T19:55:02.022475-06:00"
                },
                {
                    "id": "5f0aa5dd-ae34-47e4-90d0-dac2f87e09a2",
                    "post": "93fc5481-2ba2-404b-ac2f-567f92dfc855",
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
                    "comment": "This is a test",
                    "contentType": "text/plain",
                    "published": "2019-04-06T19:54:30.077519-06:00"
                },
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
    ],
    "count": 3
}
```

</p>
</details>