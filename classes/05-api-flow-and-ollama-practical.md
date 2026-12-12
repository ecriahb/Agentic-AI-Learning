# Class 05 — Student API Flow and Ollama REST API Practical

This class connects the API concepts to the trainer's Python-client/Java-server diagram and the Ollama API example.

## 1. Python Client → Java API Server → PostgreSQL

**Standard English definition — Interview answer**

> In a client-server data retrieval flow, the client sends an HTTP request to an API exposed by the application server. The server processes the request, interacts with the database when required, and returns the result to the client in an HTTP response.

**Trainer diagram flow:**

`Python Client → Java REST API Server → PostgreSQL`

1. Python client students data request karta hai.
2. Request Java server ke endpoint par jaati hai.
3. Java server request process karta hai.
4. Server PostgreSQL se students data retrieve karta hai.
5. Java server HTTP response Python client ko bhejta hai.

Illustrative endpoint from the diagram: `http://54.56.54.21:8080/api/students`

This is a diagram example, not a verified live endpoint.

## 2. Ollama API

**Standard English definition — Interview answer**

> The Ollama API is an HTTP-based interface that allows client applications to interact with models running through an Ollama server.

**Simple explanation:** Ollama local machine par model serve kar sakta hai aur HTTP API provide karta hai.

Base URL used in our example: `http://localhost:11434`

### Endpoints discussed

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/generate` | POST | Prompt ke basis par text generate karna |
| `/api/chat` | POST | Chat-style messages ke saath response lena |
| `/api/tags` | GET | Locally available models/tags list karna |
| `/api/pull` | POST | Model download/pull karna |
| `/api/delete` | DELETE | Local model ko delete karna |

## 3. Python Requests Library

**Standard English definition — Interview answer**

> The Python Requests library is an HTTP client library that enables Python programs to send HTTP requests and handle server responses.

**Simple explanation:** Python code se GET/POST jaise HTTP requests bhejne aur responses read karne ke liye `requests` library use kar sakte hain.

## 4. Python Client Calling Ollama

Earlier example:

```python
import requests

url = "http://localhost:11434/api/generate"

payload = {
    "model": "gemma3:1b",
    "prompt": "What is Kubernetes?",
    "stream": False
}

response = requests.post(url, json=payload)
print(response.json()["response"])
```

### Understand each line

| Code | Explanation |
|---|---|
| `import requests` | Python HTTP requests library import karta hai. |
| `url` | Ollama generate endpoint define karta hai. |
| `payload` | JSON data jo server ko bhejna hai. |
| `model` | Ollama mein available model ka naam. |
| `prompt` | User ka input text. |
| `stream: False` | Non-streaming response request karta hai. |
| `requests.post(url, json=payload)` | HTTP POST request bhejta hai aur payload ko JSON ke roop mein send karta hai. |
| `response.json()` | JSON response ko Python data structure mein parse karta hai. |
| `["response"]` | Parsed response mein generated text field access karta hai. |

## 5. Request Flow

```text
Python Script
    |
    | POST /api/generate
    | JSON: model + prompt + stream
    v
Ollama Server (localhost:11434)
    |
    v
Gemma model (gemma3:1b)
    |
    v
Generated response
    |
    v
Python client reads response JSON
```

## 6. Practical Checklist

- [ ] Ollama installed and running.
- [ ] Required model is available locally.
- [ ] Python `requests` package is installed.
- [ ] Base URL and endpoint are correct.
- [ ] JSON payload contains the model and prompt.
- [ ] Response is inspected before accessing a JSON field.

Install command, when needed:

`python -m pip install requests`

## 7. Important Interview Distinction

| Term | Meaning |
|---|---|
| Gemma | The language model. |
| Ollama | The local model runtime/server. |
| `/api/generate` | The HTTP API endpoint. |
| Python Requests | The HTTP client library used by the Python script. |
| JSON | The data format used for the request and response. |

## Check your understanding

1. What is the role of the Python client in the student-data flow?
2. What is the role of the Java server and PostgreSQL database?
3. What is the Ollama API base URL used in this example?
4. Which HTTP method is used for `/api/generate`?
5. What does `response.json()["response"]` access?
6. Explain the difference between Ollama, Gemma and the API endpoint.
