### Fetch user by token (can be used to distinguish if user token exists)

**Request**

`GET /user-tokens/{token}`

**Success response headers**
```
HTTP/1.1 200 OK
Content-Type: application/hal+json
```
**Success response body**
```json
{
  "_links":{
    "self":{
      "href":"http://localhost:8080/user-tokens/a20f45eb-5edc-44d4-a91a-7fa3554a091b"
    },
    "userCueCategories":{
      "href":"http://localhost:8080/user-tokens/a20f45eb-5edc-44d4-a91a-7fa3554a091b/categories"
    },
    "userCues":{
      "href":"http://localhost:8080/user-tokens/a20f45eb-5edc-44d4-a91a-7fa3554a091b/cues"
    },
  },
  "token":"a20f45eb-5edc-44d4-a91a-7fa3554a091b"
}
```
**Error response headers**
```
HTTP/1.1 404 Not Found
```

### Obtain a new user token

**Request**

`POST /user-tokens`

**Success response headers**

```
HTTP/1.1 201 Created
Location: http://localhost:8080/user-tokens/3b394585-e84c-4df8-9aa0-9fd067ed66ce
```