# Class 03 — API, REST API and Client-Server Architecture

## 1. What is an API?

API ka full form **Application Programming Interface** hai. API ek defined interface/contract provide karta hai jiske through ek software doosre software ki functionality ya data request kar sakta hai.

Example: Python client kisi Java server se students ka data maang sakta hai. Client ko database ke internal implementation ko directly access karna zaroori nahi; woh server ke API contract ko follow karta hai.

## 2. API vs REST API

- **API:** broad term; software components ke beech interaction ka interface.
- **REST API:** web APIs design karne ka ek style, jo HTTP aur REST principles ka use karta hai.

Har API REST API nahi hota.

## 3. Client-server architecture

Trainer ke diagram mein:

- **Client:** Python application.
- **Server:** Java application.
- **Server address:** illustrative IP `54.56.54.21`, port `8080`.
- **Database:** PostgreSQL, jahan students data stored hai.

Conceptual flow:

`Python Client → HTTP Request → Java Server → PostgreSQL`

Response:

`PostgreSQL → Java Server → HTTP Response → Python Client`

The IP/port are examples from the diagram, not a claim that a live server exists there.

## 4. HTTP endpoint / URL

Endpoint woh URL/address hota hai jahan client API request bhejta hai.

Illustrative example:

`http://54.56.54.21:8080/api/students`

Parts:

- `http`: scheme/protocol.
- `54.56.54.21`: host/IP.
- `8080`: port.
- `/api/students`: resource path.

## 5. HTTP methods covered

| Method | Basic purpose | Example intention |
|---|---|---|
| GET | Read/retrieve data | Students list lena |
| POST | Create/submit data | Naya student add karna |
| PUT | Replace/update a resource | Student record update/replace karna |
| DELETE | Delete a resource | Student record delete karna |

The API's actual behaviour depends on the endpoint implementation and its contract.

## 6. API request and response

Client request bhejta hai. Server request process karke response return karta hai. Request mein endpoint, method, headers aur (where applicable) body hoti hai. Response mein status, headers aur response body ho sakti hai.

## Quick revision

- API is the interface/contract between software components.
- REST API is one style of API design using HTTP.
- Client sends a request; server processes and sends a response.
- Endpoint identifies the resource/API location.
- HTTP method communicates the intended operation.

## Check your understanding

1. API aur REST API mein kya difference hai?
2. Client aur server ke roles kya hain?
3. Endpoint mein host, port aur path ka kya role hai?
4. GET aur POST ka typical use kya hai?
