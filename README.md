# 📄 Agentic RAG: chat with your PDFs

A small **Streamlit** web app where you upload one or more PDF files and then **chat with them**.
It's built with **LangChain** using an *agentic* RAG approach: the LLM is an agent that **decides for itself** when to search your documents and what to search for.

---

## 🤔 What is RAG, and what makes it "agentic"?

**RAG (Retrieval-Augmented Generation)** means giving an LLM the relevant pieces of *your* data at question time, so it can answer about things it was never trained on (your PDFs).

| | Classic RAG | Agentic RAG (this project) |
|---|---|---|
| Retrieval | Runs on **every** question, as a fixed step | Is a **tool** the agent can choose to call |
| Search query | The user's question, word for word | The agent **writes its own** query |
| Small talk ("hi") | Still searches the documents | Just replies, no search |
| Not enough info | Answers with whatever it found | Can **search again** with a better query |

---

## ⚙️ How it works

```
 Upload PDFs ──► Load ──► Split into chunks ──► Embed ──► Vector store
                                                              │
                                                              ▼
 You ask a question ──► Agent (Groq LLM) ──decides──► retrieve_context tool
                              ▲                               │
                              └──────── relevant chunks ◄─────┘
                              │
                              ▼
                           Answer
```

1. **Upload**: you pick PDF files in the browser (`st.file_uploader`). They are saved to `./doc_files/`.
2. **Load**: `PyPDFDirectoryLoader` reads every PDF in that folder and gives back one document per page.
3. **Split**: `RecursiveCharacterTextSplitter` cuts the pages into chunks of about 1000 characters, with a 200-character overlap so a sentence that falls on a boundary isn't lost.
4. **Embed**: each chunk becomes a vector (a list of numbers that captures its meaning) using OpenAI's `text-embedding-3-large`.
5. **Store**: the vectors go into an `InMemoryVectorStore` (kept in RAM, so nothing to set up).
6. **Tool**: `retrieve_context(query)` runs a similarity search and returns the 3 closest chunks.
7. **Agent**: `create_agent` combines the LLM (`openai/gpt-oss-20b` on **Groq**), the tool, a system prompt and memory (`InMemorySaver`), so follow-up questions work.
8. **Chat**: a chat UI (`st.chat_input` / `st.chat_message`) shows the conversation. The history is kept in `st.session_state`.

> 💡 **Streamlit tip:** Streamlit re-runs the whole script on every interaction. That's why the agent, the documents and the chat history are stored in `st.session_state`, which survives those re-runs.

---

## 🧰 Tech stack

- [Streamlit](https://streamlit.io/): the web UI
- [LangChain](https://python.langchain.com/) + [LangGraph](https://langchain-ai.github.io/langgraph/): the agent, tools, loaders, splitter and memory
- [Groq](https://console.groq.com/): fast LLM inference (`openai/gpt-oss-20b`)
- [OpenAI Embeddings](https://platform.openai.com/docs/guides/embeddings): `text-embedding-3-large`
- [pypdf](https://pypi.org/project/pypdf/): PDF parsing

---

## 🚀 Getting started

### 1. Clone the repo

```bash
git clone <your-repo-url>
cd rag-agent
```

### 2. Create a virtual environment and install dependencies

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install streamlit python-dotenv langchain langchain-community langchain-text-splitters \
            langchain-openai langchain-groq langgraph pypdf
```

### 3. Add your API keys

```bash
cp .env.example .env
```

Then open `.env` and fill in:

| Variable | Used for | Where to get it |
|---|---|---|
| `OPENAI_API_KEY` | Embeddings (paid, billed per token) | https://platform.openai.com/api-keys |
| `GROQ_API_KEY` | The LLM that runs the agent (free tier) | https://console.groq.com/keys |

### 4. Create the upload folder

The app saves uploaded PDFs to `./doc_files/`, so that folder has to exist:

```bash
mkdir doc_files
```

### 5. Run the app

```bash
streamlit run rag_agent.py
```

It opens in your browser at `http://localhost:8501`. Upload your PDFs, wait for **Processing...** to finish, then start asking questions.

---

## 💬 Example questions

- "Summarize this document in 5 bullet points."
- "What does the document say about *&lt;topic&gt;*?"
- "Who are the main people or companies mentioned?"
- "hi" (the agent replies directly and doesn't search)

---

## 📁 Project structure

```
rag-agent/
├── rag_agent.py      # The whole app: indexing, agent and Streamlit UI
├── .env.example      # Template for your API keys
├── .gitignore        # Keeps .env and uploaded PDFs out of git
└── README.md
```

---

## ⚠️ Limitations and ideas for improvement

- **In-memory storage**: the vector store disappears when the app restarts. A persistent store such as Chroma, FAISS or pgvector would keep it.
- **Single conversation**: the agent uses a fixed `thread_id`, so every browser tab shares one memory.
- **Folder-based loading**: every PDF in `doc_files/` gets indexed, including files left over from earlier runs.
- **Ideas**: show page-number citations, stream the answers token by token, add a "Clear chat" button, or switch to free embeddings (Gemini or Ollama).

---

## 📚 Learning project

This repo is part of my **GenAI learning series**, where I build hands-on projects with LangChain, agents and RAG.
