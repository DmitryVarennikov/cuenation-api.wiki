### Obtain cues user subscribed on

**Request**

`GET /user-tokens/{token}/cues?page=1&size=20`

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
    "next":{
      "href":"http://localhost:8080/user-tokens/6ec867de-6b3d-4633-af92-f9f623c97e2b/cues?page=1&size=1&sort=createdAt,desc"
    },
    "self":{
      "href":"http://localhost:8080/user-tokens/6ec867de-6b3d-4633-af92-f9f623c97e2b/cues?size=1{&page,sort}",
      "templated":true
    }
  },
  "_embedded":{
    "userCues":[
      {
        "id":"53e6f2f1837125a9f614a0cd",
        "categoryId":"421ff2f1837125a9f614a0aa",
        "title":"Ace Ventura - The Dance Temple (2014-08-02)",
        "link":"http://cuenation.com?page=tracklist&folder=promos&filename=AV+BOOM+2014+SET+MP3.cue",
        "createdAt":1407570774000
      }
    ]
  },
  "page":{
    "size":1,
    "totalElements":5,
    "totalPages":5,
    "number":0
  }
}
```
**Error response headers** (*user was not found*)
```
HTTP/1.1 404 Not Found
```

### Mark cues user subscribed on as viewed

**Request**

`PUT /user-tokens/{token}/cues`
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
Content-Length: 0
```

