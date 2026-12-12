# Class 01 — LLM, Tokens, Tokenization and Embeddings

## 1. What is an LLM?

LLM ka full form **Large Language Model** hai. Ye AI model text ko process karke context ke basis par agla text/token predict karta hai. Iska use questions answer karne, text summarize karne, explanations dene aur text generate karne jaise kaamon mein hota hai.

Important distinction:

- **LLM** model hai.
- **API** model ya service tak pahunchne ka interface ho sakta hai.
- **Ollama** ek local model runtime/server hai jo model ko run kar sakta hai aur API expose kar sakta hai.

## 2. What is a token?

Token text ka chhota unit hota hai jise tokenizer model ke input/output ke liye use karta hai. Token zaroori nahi ki ek complete word ho. Token word, word ka part, punctuation ya whitespace-related unit ho sakta hai.

Example (illustrative only):

`"Hello, world!"` ko tokenizer multiple tokens mein split kar sakta hai. Exact split tokenizer/model par depend karta hai.

## 3. Tokenization

Tokenization text ko tokens mein convert karne ki process hai.

**Flow:**

`Input text → Tokenizer → Tokens → Token IDs → Model`

Model text ko directly human-readable form mein process nahi karta; tokenizer text ko model ke vocabulary ke token IDs mein map karta hai.

## 4. Token IDs

Har vocabulary token ka ek numeric ID hota hai. Token ID model ke liye token ko identify karta hai.

Example (sirf samjhane ke liye; actual IDs nahi):

| Token | Illustrative ID |
|---|---:|
| Hello | 101 |
| world | 205 |
| ! | 17 |

Actual token IDs tokenizer ke vocabulary par depend karte hain.

## 5. Vectors and vector embeddings

Vector numbers ki ordered list hoti hai. Vector embedding kisi token ya text ko numbers ke vector ke roop mein represent karti hai, taaki model mathematical operations ke through representation par kaam kar sake.

Illustrative vector:

`[0.12, -0.45, 0.88, 0.31]`

Ye values example hain, kisi actual model ke embedding output nahi.

Embedding space mein related meanings wale text representations aksar ek doosre ke closer ho sakte hain. Iska exact behaviour model aur embedding method par depend karta hai.

## 6. Attention score

Attention mechanism model ko input ke different tokens ke beech relevance/context relationships calculate karne mein help karta hai.

Simple intuition: sentence mein kisi token ko process karte waqt model ko decide karna hota hai ki baaki tokens mein se kis par kitna focus karna hai. Attention scores is weighting process ka part hain.

Ye human-style conscious attention nahi hai; mathematical computation hai.

## 7. End-to-end conceptual flow

`Text → Tokenization → Token IDs → Embedding vectors → Attention computations → Model output`

## Quick revision

- Token = text ka processing unit.
- Tokenization = text ko tokens mein split karna.
- Token ID = vocabulary mein token ka numeric identifier.
- Vector = numbers ki ordered list.
- Embedding = token/text ki vector representation.
- Attention score = tokens ke beech relevance/weighting calculation ka part.

## Check your understanding

1. Kya token hamesha ek complete word hota hai?
2. Tokenization aur embedding mein kya difference hai?
3. Token ID ka purpose kya hai?
4. Attention scores model ko kis tarah help karte hain?
