# Neural Breakdance Coach (Brain‑teacher)

An interactive RAG‑powered bot that gives advice on breakdancing.  
Two modes:  
- **Normal mode (OpenAI + RAG)** – accurate answers based on a knowledge base (Google Docs).  
- **Fun mode (FRED‑T5)** – humorous, creative responses.  

Features: age filtering (18–30 years), safety control (blocked topics), personalization (special dialog for a 26‑year‑old named Dima, who gets banned for asking about "twist").  
Runs in **Google Colab** or locally (with dependencies installed).

---

## 🧠 Features

- Loads knowledge base from **Google Docs** (breakdance text).
- Vector search + **HyDE**, **re‑ranking**, and **long‑context reordering** via LlamaIndex.
- Two LLMs:
  - **OpenAI GPT‑3.5‑turbo** (RAG‑powered)
  - **FRED‑T5‑1.7B** (fun mode, from ai‑forever)
- Filters dangerous topics (drugs, weapons, cryptocurrencies…).
- Special triggers:
  - “I can’t do anything” → suggests 100 push‑ups, 100 squats, 100 sit‑ups, 10 km run every day for a month.
  - “Can I train more?” → replies “It will be tasty.”
- Age gate (18–30). For age 26: asks “Are you Dima?” and blocks the user if they mention “twist”.
- Commands:
  - `/fun` – switch to fun mode (FRED‑T5)
  - `/normal` – switch to normal mode (OpenAI RAG)
  - `/exit` – restart the session (ask age again)

---

## 🛠 Technologies

- Python 3.9+
- **LlamaIndex** (indexing, RAG, postprocessing)
- **OpenAI API** (embeddings, GPT‑3.5‑turbo)
- **FRED‑T5‑1.7B** (Google/ai‑forever transformer)
- **Hugging Face Transformers**, sentencepiece, accelerate
- **NumPy**, **requests**

---

## Author
Dmitrii Trofimchuk
GitHub: https://github.com/artrokza-lang 
