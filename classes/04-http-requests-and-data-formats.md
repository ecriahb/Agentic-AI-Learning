# Class 04 — HTTP Request/Response, Headers and Data Formats

Each concept includes a **Standard English Definition (Interview Answer)** and a simple explanation.

## 1. Four API Request Components

**Standard English definition — Interview answer**

> An HTTP API request can be understood through its target endpoint, HTTP method, headers and optional message body. Together, these describe where the request is sent, the intended operation, request metadata and the data being submitted.

Class learning ke liye chaar components:

1. **Endpoint:** request kahan bhejni hai.
2. **HTTP Method:** kya operation request kar rahe hain.
3. **HTTP Headers:** request ke baare mein metadata.
4. **Request Body:** server ko bheja ja raha data, where applicable.

**Technical note:** HTTP method request line ka part hota hai; headers aur body request ke alag sections hote hain. Four-component grouping learning ke liye hai.

## 2. HTTP Headers

**Standard English definition — Interview answer**

> HTTP headers are key-value fields included in HTTP requests and responses to carry metadata, such as content type, accepted response formats, authentication information and caching instructions.

**Simple explanation:** Headers request/response ke baare mein extra metadata carry karte hain.

Examples discussed:

| Header | Meaning |
|---|---|
| `Content-Type: application/json` | Request body kis format mein hai |
| `Accept: application/json` | Client kis response format ko prefer karta hai |
| `Authorization: Bearer <token>` | Authentication credential/token bhejna |

Bearer token ko secret ki tarah treat karna chahiye. Real token ko public repository, screenshots ya logs mein commit nahi karna chahiye.

## 3. Content-Type

**Standard English definition — Interview answer**

> The Content-Type header indicates the media type of the representation being sent in an HTTP message body.

**Simple explanation:** Ye batata hai ki request ya response body ka format kya hai, jaise `application/json`.

## 4. Accept

**Standard English definition — Interview answer**

> The Accept header specifies the media types that the client is willing to receive in the response.

**Simple explanation:** Client server ko batata hai ki woh response kis format mein receive karna prefer karta hai.

## 5. Authorization Bearer Token

**Standard English definition — Interview answer**

> The Authorization header carries credentials that allow a client to authenticate a request. With the Bearer scheme, the value contains a bearer access token.

**Simple explanation:** Client token server ko bhejta hai taaki server request ki authentication/authorization check kar sake. Token secret hota hai.

## 6. Request Body

**Standard English definition — Interview answer**

> The HTTP request body is the optional part of an HTTP message that carries data sent by the client to the server.

**Simple explanation:** Request body mein client woh data bhejta hai jo server ko process karna hota hai. POST/PUT requests mein body commonly use hoti hai, API contract ke according.

Illustrative JSON body:

```json
{
  "name": "Aadhya",
  "class": 3
}
```

## 7. Response Body

**Standard English definition — Interview answer**

> The HTTP response body is the optional content returned by the server to the client, often containing the requested resource, operation result or an error description.

**Simple explanation:** Response body mein server client ko result/data return karta hai.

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

## 8. JSON

**Standard English definition — Interview answer**

> JSON (JavaScript Object Notation) is a lightweight, text-based data interchange format that represents structured data using objects and arrays.

**Simple explanation:** JSON key-value pairs aur arrays ke through data represent karta hai.

```json
{
  "student": {
    "id": 1,
    "name": "Aadhya"
  }
}
```

JSON supports objects, arrays, strings, numbers, booleans and null.

## 9. XML

**Standard English definition — Interview answer**

> XML (Extensible Markup Language) is a markup language that uses user-defined tags to structure, store and transport data.

**Simple explanation:** XML data ko nested tags/elements ke through represent karta hai.

```xml
<student>
  <id>1</id>
  <name>Aadhya</name>
</student>
```

## 10. YAML

**Standard English definition — Interview answer**

> YAML (YAML Ain't Markup Language) is a human-readable data serialization language commonly used to represent structured data through indentation-based key-value pairs, lists and nested structures.

**Simple explanation:** YAML indentation aur key-value structure use karta hai. Indentation matter karti hai.

```yaml
student:
  id: 1
  name: Aadhya
```

## 11. HTTP Status Codes

**Standard English definition — Interview answer**

> An HTTP status code is a three-digit code returned by a server to indicate the outcome of an HTTP request.

| Code | Meaning |
|---:|---|
| 200 | OK — request successful |
| 201 | Created |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized — authentication is required or has failed |
| 403 | Forbidden — server understood the request but refuses access |
| 404 | Not Found |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

The exact response body and application behaviour can depend on the API implementation.

## 12. Request-Response Structure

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

## Quick interview revision

| Concept | Interview-ready definition |
|---|---|
| HTTP headers | Key-value metadata in HTTP messages. |
| Content-Type | Describes the media type of the message body. |
| Accept | Lists response media types the client can accept. |
| Request body | Optional data sent by the client. |
| Response body | Optional content returned by the server. |
| JSON | Lightweight text-based data interchange format. |
| XML | Markup language using tags to structure data. |
| YAML | Human-readable data serialization format. |
| Status code | Three-digit indicator of the request outcome. |

## Check your understanding

1. What is the difference between Content-Type and Accept?
2. What is the purpose of an Authorization Bearer token?
3. Differentiate between request body and response body.
4. Compare JSON, XML and YAML.
5. What is the difference between HTTP 401 and 403?
