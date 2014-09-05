### Obtain cue categories user subscribed on

**Request**

`GET /user-tokens/{token}/cue-categories`

**Success response headers**

```
HTTP/1.1 200 OK
Content-Type: application/hal+json
```

**Success response body**

**!IMPORTANT:** `_embedded` section is omitted when there are no entries
```json
{
  "_links":{
    "self":{
      "href":"http://localhost:8080/user-tokens/29421d33-056d-4734-a94b-5eea5fa80bfd/cue-categories"
    }
  },
  "_embedded":{
    "userCueCategories":[
      {  
        "id":"53e3f55779261ba4e6388256",
        "name":"A State of Trance",
        "host":"with Armin van Buuren",
        "link":"http://cuenation.com/?page=cues&folder=asot"
      },
      {
        "id":"53e3f55779261ba4e638844e",
        "name":"Various Sets",
        "host":null,
        "link":"http://cuenation.com/?page=cues&folder=various"
      }
    ]
  }
}
```

### Subscribe user for given categories

**Request headers**

```
Content-Type: application/json
```

**Request body**

`PUT /user-tokens/{token}/cue-categories`
```json
{
  "ids":[
    "53e3f55779261ba4e6388282",
    "53e3f55779261ba4e638844e"
  ]
}
```

**Success response headers**

```
HTTP/1.1 200 OK
Location: http://localhost:8080/user-tokens/{token}/cue-categories
```
