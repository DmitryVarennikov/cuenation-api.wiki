### Obtain available cue categories 

**Request**

`GET /cue-categories`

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
      "href":"http://localhost:8080/cue-categories"
    }
  },
  "_embedded":{  
    "cueCategories":[  
      {  
        "id":"53e3f55779261ba4e6388256",
        "name":"A State of Trance",
        "host":"with Armin van Buuren",
        "link":"http://cuenation.com/?page=cues&folder=asot"
      }
    ]
  }
}
```