[Obtain cue categories user subscribed on](#Obtain cue categories user subscribed on)
[Subscribe user for given categories](#Subscribe user for given categories)

### Obtain cue categories user subscribed on

**Request**

`GET /user-tokens/{token}/categories`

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

### Subscribe user for given categories

**Request headers**

```
Content-Type: application/json
```

**Request body**

`PUT /user-tokens/{token}/categories`
```json
{
  "category_ids":[
    "53e3f55779261ba4e6388282",
    "53e3f55779261ba4e638844e"
  ]
}
```

**Success response headers**

```
HTTP/1.1 200 OK
Location: http://localhost:8080/user-tokens/{token}/categories
```
