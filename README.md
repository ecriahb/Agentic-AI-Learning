# Agentic AI Learning

A class-wise learning notebook for the LLM and API concepts covered so far.

> **Scope:** This repository intentionally contains only the topics already covered in our learning sessions. New syllabus topics will be added only when they are studied.

## Learning notes

| Class | Topics | Notes |
|---|---|---|
| 01 | LLM, tokens, tokenization, token IDs, vectors, vector embeddings, attention score | [Class 01](classes/01-llm-tokenization-and-embeddings.md) |
| 02 | LLM model files, local vs cloud models, Ollama, vLLM, Gemma, input/output tokens and billing | [Class 02](classes/02-models-runtimes-and-token-billing.md) |
| 03 | API, REST API, client-server architecture, endpoint/URL, HTTP methods | [Class 03](classes/03-api-rest-and-client-server.md) |
| 04 | HTTP headers, request/response body, JSON, XML, YAML, four request components, status codes | [Class 04](classes/04-http-requests-and-data-formats.md) |
| 05 | Python client to Java API server, PostgreSQL student-data flow, Ollama REST API endpoints, Python requests.post() | [Class 05](classes/05-api-flow-and-ollama-practical.md) |

## Suggested study order

1. Read one class note at a time.
2. Understand the diagram and example before moving ahead.
3. Type and run the practical code yourself; do not rely only on copy/paste.
4. Add questions or corrections to the relevant class note as you study.

## Core architecture covered so far

`Python Client → HTTP/REST API Request → API Server / Ollama → Model or Database → HTTP Response`

This is a conceptual summary of the examples discussed. The Java + PostgreSQL student-data flow and the local Ollama + Gemma flow are separate examples.

## Progress

- [x] LLM and token/embedding fundamentals
- [x] Model files, runtimes, local/cloud usage and token billing
- [x] API, REST API and client-server basics
- [x] HTTP request/response structure and data formats
- [x] Ollama API endpoint overview and Python request example

---

Notes are written in beginner-friendly Hinglish. The repository will grow class by class as concepts are actually studied.
