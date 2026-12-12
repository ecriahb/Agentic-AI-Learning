# Class 03 — API, REST API and Client-Server Architecture

Each concept includes a **Standard English Definition (Interview Answer)** followed by a simple explanation.

## 1. API (Application Programming Interface)

**Standard English definition — Interview answer**

> An API is a defined set of rules and interfaces that allows one software application or component to communicate with and use the functionality or data provided by another application or component.

**Simple explanation:** API ek defined interface/contract hai jiske through ek software doosre software ki functionality ya data request kar sakta hai.

Example: Python client Java server se students ka data maangta hai. Client ko database ka internal implementation directly access karne ki zaroorat nahi; woh server ke API contract ko follow karta hai.

## 2. REST API

**Standard English definition — Interview answer**

> A REST API is an API designed according to the principles of Representational State Transfer (REST). It commonly uses HTTP methods to operate on resources identified by URLs and exchanges representations of those resources.

**Simple explanation:** REST API web APIs design karne ka ek architectural style hai jo HTTP aur REST principles use karta hai. Har API REST API nahi hota.

### API vs REST API

- API is the broad concept of an interface between software components.
- REST is one architectural style used to design web APIs.

## 3. Client-Server Architecture

**Standard English definition — Interview answer**

> Client-server architecture is a computing model in which a client requests data or services from a server, and the server processes the request and returns a response.

**Simple explanation:** Client request bhejta hai; server request process karke response return karta hai.

Trainer ke diagram mein:
- **Client:** Python application.
- **Server:** Java application.
- **Server address:** illustrative IP `54.56.54.21`, port `8080`.
- **Database:** PostgreSQL, jahan students data stored hai.

**Request flow:** `Python Client → HTTP Request → Java Server → PostgreSQL`

**Response flow:** `PostgreSQL → Java Server → HTTP Response → Python Client`

The IP/port are examples from the diagram, not a claim that a live server exists there.

## 4. HTTP Endpoint

**Standard English definition — Interview answer**

> An API endpoint is a specific URL at which an API resource or operation can be accessed by a client.

**Simple explanation:** Endpoint woh URL/address hai jahan client API request bhejta hai.

Illustrative example: `http://54.56.54.21:8080/api/students`

Parts:
- `http`: scheme/protocol.
- `54.56.54.21`: host/IP.
- `8080`: port.
- `/api/students`: resource path.

## 5. HTTP Methods

**Standard English definition — Interview answer**

> HTTP methods indicate the intended action to be performed on a resource by an HTTP request.

| Method | Standard purpose | Example intention |
|---|---|---|
| GET | Retrieve a resource | Students list lena |
| POST | Submit data, commonly to create a resource | Naya student add karna |
| PUT | Create or replace the state of a resource at a known URI | Student record update/replace karna |
| DELETE | Remove a resource | Student record delete karna |

The API's actual behaviour depends on the endpoint implementation and its contract.

## 6. API Request and Response

**Standard English definition — Interview answer**

> An API request is a message sent by a client to an API endpoint to perform an operation or retrieve data. An API response is the message returned by the server containing the result of processing that request.

**Simple explanation:** Client request bhejta hai; server process karke response deta hai. Request mein endpoint, method, headers aur, where applicable, body hoti hai. Response mein status code, headers aur response body ho sakti hai.

## Quick interview revision

| Concept | Interview-ready definition |
|---|---|
| API | A defined interface that enables software components to communicate. |
| REST API | An API designed using REST principles, commonly over HTTP. |
| Client-server | An architecture where clients request services and servers respond. |
| Endpoint | A specific URL through which an API resource or operation is accessed. |
| HTTP method | Indicates the intended action for an HTTP request. |
| API request | A client message sent to an API endpoint. |
| API response | The server's reply to an API request. |

## Check your understanding

1. What is an API, and why is it used?
2. What is the difference between an API and a REST API?
3. Explain client-server architecture using the Python and Java example.
4. What are the components of the example endpoint URL?
5. What is the typical purpose of GET, POST, PUT and DELETE?
