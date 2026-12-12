# Class 01 — LLM, Tokens, Tokenization and Embeddings

Each concept has a **Standard English Definition (Interview Answer)** followed by a simple explanation and example.

## 1. Large Language Model (LLM)

**Standard English definition — Interview answer**

> A Large Language Model (LLM) is a machine learning model trained on large amounts of text data to understand and generate human-like text. It processes input as tokens and generates output by predicting token sequences based on the context.

**Simple explanation (Hinglish):** LLM ek AI model hai jo text ko process karta hai aur context ke basis par agla token predict karke response generate karta hai. Iska use question answering, summarization, explanation aur text generation mein hota hai.

**Remember the distinction:**
- LLM = the model.
- API = an interface through which software can access a model or service.
- Ollama = a local model runtime/server that can run a model and expose an API.

## 2. Token

**Standard English definition — Interview answer**

> A token is the basic unit of text that a language model processes. A token may represent a complete word, part of a word, punctuation mark, or another text unit, depending on the tokenizer.

**Simple explanation:** Token text ka chhota processing unit hota hai. Token hamesha ek complete word nahi hota.

Example (illustrative only): `"Hello, world!"` can be split into multiple tokens. The exact split depends on the tokenizer/model.

## 3. Tokenization

**Standard English definition — Interview answer**

> Tokenization is the process of converting input text into smaller units called tokens, which can then be mapped to token IDs and processed by a language model.

**Simple explanation:** Tokenization text ko tokens mein divide karne ki process hai.

**Flow:** `Input text → Tokenizer → Tokens → Token IDs → Model`

## 4. Token ID

**Standard English definition — Interview answer**

> A token ID is a numerical identifier assigned to a token in a tokenizer's vocabulary. Language models use these IDs as numerical representations of token units in their input and output sequences.

**Simple explanation:** Vocabulary mein har token ka ek numeric ID hota hai. Model token ko us ID ke through identify karta hai.

Illustrative values only:

| Token | Example ID |
|---|---:|
| Hello | 101 |
| world | 205 |
| ! | 17 |

Actual IDs depend on the tokenizer vocabulary.

## 5. Vector

**Standard English definition — Interview answer**

> A vector is an ordered collection of numerical values that represents information in a multidimensional mathematical space.

**Simple explanation:** Vector numbers ki ordered list hoti hai.

Example: `[0.12, -0.45, 0.88, 0.31]`. These are illustrative values, not actual model output.

## 6. Vector Embedding

**Standard English definition — Interview answer**

> A vector embedding is a numerical representation of data, such as a token or text, in a multidimensional vector space. It enables machine learning models to perform mathematical operations on semantic or contextual representations.

**Simple explanation:** Embedding kisi token ya text ko numbers ke vector ke form mein represent karti hai. Embedding space mein related meanings wale representations aksar ek doosre ke closer ho sakte hain; exact behaviour model aur embedding method par depend karta hai.

## 7. Attention Score

**Standard English definition — Interview answer**

> An attention score is a numerical value used by an attention mechanism to determine how much focus one token should place on other tokens when computing a contextual representation.

**Simple explanation:** Sentence mein kisi token ko process karte waqt model ko calculate karna hota hai ki doosre tokens context ke liye kitne relevant hain. Attention scores is weighting calculation ka part hain. Ye mathematical computation hai, human-style conscious attention nahi.

## 8. End-to-end conceptual flow

`Text → Tokenization → Token IDs → Embedding vectors → Attention computations → Model output`

## Quick interview revision

| Concept | One-line answer |
|---|---|
| LLM | A model trained on large text datasets to understand and generate text. |
| Token | The basic text unit processed by a language model. |
| Tokenization | The process of splitting text into tokens. |
| Token ID | A numerical identifier for a token in a tokenizer vocabulary. |
| Vector | An ordered collection of numerical values. |
| Embedding | A vector representation of a token or other data. |
| Attention score | A value used to calculate token-to-token relevance/weighting. |

## Check your understanding

1. Is a token always a complete word?
2. What is the difference between tokenization and embedding?
3. Why does a tokenizer assign token IDs?
4. How do attention scores help a model use context?
