# DocuMind: Factual AI Document Chatbot with RAG

DocuMind is a premium, fully-functional Retrieval-Augmented Generation (RAG) document chatbot. It is implemented in **Python** using **Streamlit, LangChain, FAISS, and Gemini/OpenAI APIs**.

It allows you to upload documents (PDF, TXT, MD), split them into chunks, create high-dimensional embeddings, and query them locally using a FAISS semantic search index. Answers are factually grounded and include dynamic source reference boxes showing similarity metrics.

---

## Features

- **Local Vector Database**: Uses an in-memory FAISS database initialized and searched locally—no external database setup required.
- **Multilingual / Multidocument Support**: Upload and chat across multiple PDF, TXT, and MD files simultaneously.
- **Factual Grounding**: Powered by `gemini-2.5-flash` or `gpt-4o-mini` with strict system instructions to answer *only* from your uploaded files and avoid hallucinations.
- **Smart Source Citations**: Displays dynamic source cards indicating text excerpts and similarity relevance percentages.
- **Premium Glassmorphic UI**: Custom CSS-styled dark mode Streamlit interface with file upload, index management, and clear history options.
- **Multi-Model Provider Support**: Easily switch between **Google Gemini** and **OpenAI** via sidebar settings.

---

## Project Structure

```text
DOCUMIND-AI/
├── app.py              # Main Streamlit Python Application
├── requirements.txt    # Python Package Dependencies
├── .env.example        # Environment variables configuration template
└── README.md           # Documentation & Startup Guide
```

---

## Installation & Setup

### 1. Prerequisites
- Python 3.9, 3.10, or 3.11 installed.
- Access API key for either Google Gemini ([Google AI Studio](https://aistudio.google.com/)) or OpenAI.

### 2. Create a Virtual Environment (Recommended)
Navigate to the project directory and create a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
Run the installation command to install all required Python libraries:
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Copy the `.env.example` file to `.env`:
```bash
cp .env.example .env
```
Open `.env` in a text editor and add your API credentials:
```env
GEMINI_API_KEY=your_gemini_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
```
*(Alternatively, you can skip this step and enter your API keys directly into the sidebar text inputs in the web UI when running the app).*

### 5. Launch the Application
Start the Streamlit application:
```bash
streamlit run app.py
```

The web UI will automatically open in your default browser at **[http://localhost:8501](http://localhost:8501)**.

---

## How It Works Under The Hood

1. **Document Uploading**: When you upload a file, the Streamlit app parses it in-memory (`pypdf` for PDFs, or UTF-8 decoding for TXT/MD files).
2. **Text Chunking**: The text is split into segments of roughly 1,000 characters with a 200 character overlap using LangChain's `RecursiveCharacterTextSplitter`.
3. **Embeddings Generation**: The app uses the official LangChain integrations to call Google's `text-embedding-004` model or OpenAI's `text-embedding-3-small` to generate semantic vector embeddings.
4. **Vector Database**: An in-memory FAISS database is initialized on the fly using the generated embeddings.
5. **Retrieval**: When you query the assistant, the app embeds your question and queries the local FAISS index using cosine similarity to retrieve the top 4 most relevant context segments.
6. **Augmented Generation**: The system builds a custom prompt incorporating the retrieved context, the user query, and strict grounding instructions. This is sent to the LLM (`gemini-2.5-flash` or `gpt-4o-mini`).
7. **Citations UI Rendering**: Interactive citations are rendered inline using CSS, showing the similarity matches and source documents used.