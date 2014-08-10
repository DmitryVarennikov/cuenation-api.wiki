### Obtain available cue categories 

**Request**

`GET /cue-categories`

**Success response headers**

```
HTTP/1.1 200 OK
Content-Type: application/hal+json
```

**Success response body**

```json
[
  {
    "id":"53e3f55779261ba4e6388443",
    "name":"Uncontrolled Environment",
    "link":"http://cuenation.com/?page=cues&folder=uncontrolledenvironment"
  }
]
```