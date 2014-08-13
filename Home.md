### Bad request response example

**Response headers**

```
HTTP/1.1 400 Bad Request
Content-Type: application/hal+json
```

**Response body**

```json
{
  "timestamp":1407739767944,
  "status":400,
  "error":"Bad Request",
  "exception":"org.springframework.http.converter.HttpMessageNotReadableException",
  "message":"Could not read JSON: No content to map due to end-of-input\n at [Source: org.apache.catalina.connector.CoyoteInputStream@43ef1f1; line: 1, column: 1]; nested exception is com.fasterxml.jackson.databind.JsonMappingException: No content to map due to end-of-input\n at [Source: org.apache.catalina.connector.CoyoteInputStream@43ef1f1; line: 1, column: 1]",
  "path":"{url}"
}
```

### Not found response example

**Response headers**

```
HTTP/1.1 404 Not Found
Content-Length: 0
```

### Unsupported Media Type response example

`Content type: application/json` is expected

**Response headers**

```
HTTP/1.1 415 Unsupported Media Type
Content-Type: application/hal+json
```

**Response body**

```json
{
  "timestamp":1407801358938,
  "status":415,
  "error":"Unsupported Media Type",
  "exception":"org.springframework.web.HttpMediaTypeNotSupportedException",
  "message":"Content type '*/*;charset=UTF-8' not supported",
  "path":"{url}"
}
```

### Server error response example

**Response headers**

```
HTTP/1.1 500 Internal Server Error
Content-Type: application/hal+json
```

**Response body**

```json
{
  "timestamp":1407552886827,
  "status":500,
  "error":"Internal Server Error",
  "exception":"java.lang.IndexOutOfBoundsException",
  "message":"Index: 0, Size: 0",
  "path":"{url}"
}
```

