# Class 05 — Student API Flow and Ollama REST API Practical

## 1. Python client → Java API server → PostgreSQL

Trainer ke diagram ka conceptual flow:

`Python Client → Java REST API Server → PostgreSQL`

1. Python client students data request karta hai.
2. Request Java server ke endpoint par jaati hai.
3. Java server request process karta hai.
4. Server PostgreSQL se students data retrieve karta hai.
5. Java server HTTP response Python client ko bhejta hai.

Illustrative endpoint from the diagram:

`http://54.56.54.21:8080/api/students`

This is a diagram example, not a verified live endpoint.

## 2. Ollama API

Ollama local machine par model serve kar sakta hai aur HTTP API provide karta hai.

Base URL used in our example:

`http://localhost:11434`

Endpoints discussed:

| Endpoint | Method | Purpose |
|---|---|---|
| `/api/generate` | POST | Prompt ke basis par text generate karna |
| `/api/chat` | POST | Chat-style messages ke saath response lena |
| `/api/tags` | GET | Locally available models/tags list karna |
| `/api/pull` | POST | Model download/pull karna |
| `/api/delete` | DELETE | Local model ko delete karna |

## 3. Python client calling Ollama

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

- `import requests`: Python HTTP requests library import karta hai.
- `url`: Ollama generate endpoint.
- `payload`: JSON data jo server ko bhejna hai.
- `model`: model name configured/pulled in Ollama.
- `prompt`: user ka input.
- `stream: False`: response ko non-streaming mode mein request karta hai.
- `requests.post(..., json=payload)`: HTTP POST request bhejta hai aur payload ko JSON ke roop mein send karta hai.
- `response.json()`: JSON response ko Python data structure mein parse karta hai.
- `["response"]`: generated text field access karta hai.

## 4. Request flow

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

## 5. Practical checklist

- [ ] Ollama installed and running.
- [ ] Required model is available locally.
- [ ] Python `requests` package is installed.
- [ ] Base URL and endpoint are correct.
- [ ] JSON payload contains the model and prompt.
- [ ] Response is inspected before accessing a JSON field.

Example install command, when needed:

`python -m pip install requests`

## 6. Important distinction

- Gemma = model.
- Ollama = local model runtime/server.
- `/api/generate` = HTTP API endpoint.
- Python `requests` = client library used to send the request.
- JSON = request/response data format.

## Check your understanding

1. Ollama ka base URL kya tha?
2. `/api/generate` ke liye kaunsa HTTP method use kiya?
3. `payload` mein kaunse fields the?
4. `response.json()["response"]` kya access karta hai?
5. Ollama, Gemma aur REST API ka role alag-alag kaise hai?
