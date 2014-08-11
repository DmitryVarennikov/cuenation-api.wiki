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
  "path":"/user-tokens/6ec867de-6b3d-4633-af92-f9f623c97e2b/cues"
}
```