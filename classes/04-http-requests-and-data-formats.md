# Class 04 — HTTP Request/Response, Headers and Data Formats

## 1. Four request components

Class mein API request ko samajhne ke liye chaar main components group kiye gaye:

1. **Endpoint:** request kahan bhejni hai.
2. **HTTP Method:** kya operation request kar rahe hain.
3. **HTTP Headers:** request ke baare mein metadata.
4. **Request Body:** server ko bheja ja raha data, where applicable.

Technical note: HTTP method request line ka part hota hai; headers aur body request ke alag sections hote hain. Four-component grouping learning ke liye hai.

## 2. HTTP headers

Headers key-value metadata carry karte hain.

Examples discussed:

| Header | Meaning |
|---|---|
| `Content-Type: application/json` | Request body kis format mein hai |
| `Accept: application/json` | Client kis response format ko prefer karta hai |
| `Authorization: Bearer <token>` | Authentication credential/token bhejna |

Bearer token ko secret ki tarah treat karna chahiye. Real token ko public repository, screenshots ya logs mein commit nahi karna chahiye.

## 3. Request body

Request body woh data hota hai jo client server ko bhejta hai. GET requests mein body generally use nahi hoti; POST/PUT requests mein data body mein bheja ja sakta hai, API contract ke according.

Illustrative JSON body:

```json
{
  "name": "Aadhya",
  "class": 3
}
```

This is only an example payload.

## 4. Response body

Response body server se client ko return kiya gaya data hota hai. Student API example mein response body students data ho sakta hai.

Illustrative response:

```json
{
  "students": [
    {
      "id": 1,
      "name": "Aadhya",
      "class": 3
    }
  ]
}
```

## 5. JSON, XML and YAML

These are data representation/serialization formats discussed in class.

### JSON

```json
{
  "student": {
    "id": 1,
    "name": "Aadhya"
  }
}
```

JSON uses objects, arrays, strings, numbers, booleans and null.

### XML

```xml
<student>
  <id>1</id>
  <name>Aadhya</name>
</student>
```

XML represents data using nested tags/elements.

### YAML

```yaml
student:
  id: 1
  name: Aadhya
```

YAML uses indentation and key-value structure. Indentation matters.

## 6. HTTP status codes covered

| Code | Meaning |
|---:|---|
| 200 | OK / request successful |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized / authentication required or failed |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

The exact response body and meaning in an application can depend on its API implementation.

## 7. Request-response shape

```text
REQUEST
  Endpoint / URL
  HTTP Method
  HTTP Headers
  Request Body (if applicable)

RESPONSE
  Status Code
  HTTP Headers
  Response Body (if applicable)
```

## Quick revision

- Endpoint tells where to send a request.
- Method tells the intended operation.
- Headers carry metadata.
- Request body carries client-supplied data.
- Response body carries server-returned data.
- JSON, XML and YAML are data formats.

## Check your understanding

1. Content-Type aur Accept mein kya difference hai?
2. Authorization Bearer token ka purpose kya hai?
3. Request body aur response body mein kya difference hai?
4. JSON, XML aur YAML ka basic structural difference kya hai?
5. 401 aur 403 ka broad difference kya hai?
