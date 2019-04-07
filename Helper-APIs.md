## Endpoints List:
*[/author/{author_id}/follower](#1)*<br>
*[/author/{author_id}/following](#2)*<br>
*[/author/{author_id}/madepost](#3)*<br>

## Endpoint: <a name="1">`/author/{author_id}/follower`</a>
Get a list of users that are following given author.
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
Get a list of authors that current user is following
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
	"query": "friends",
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
