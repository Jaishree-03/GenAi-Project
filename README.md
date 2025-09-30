# 📄 RAG with Ollama + FAISS + Streamlit

This project implements a **Retrieval-Augmented Generation (RAG)** pipeline using:

- [Ollama](https://ollama.com/) for embeddings & LLM inference
- [FAISS](https://github.com/facebookresearch/faiss) for vector similarity search
- [Streamlit](https://streamlit.io/) for a simple web UI
- Cloudflared for exposing the app publicly

## 🚀 Features
- Upload **PDF** or **DOCX** documents
- Extract and chunk text into manageable pieces
- Generate embeddings with **nomic-embed-text** via Ollama
- Store & search chunks with **FAISS vector database**
- Query documents in natural language and get AI-generated answers with context
- Simple, interactive **Streamlit UI**

---

## 🛠️ Installation & Setup

### 1. Install dependencies
```bash
pip install streamlit pyngrok python-docx PyPDF2 faiss-cpu requests tqdm
```

### 2. Install Ollama
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Start Ollama:
```bash
ollama serve
```

### 3. Pull required models
```bash
ollama pull nomic-embed-text
ollama pull gemma3:1b
```

### 4. Run Streamlit app
```bash
streamlit run app.py --server.port 8501 --server.headless true
```

(Optionally use **cloudflared** to expose the app URL.)

---

## 📂 Project Structure
```
RAG.ipynb        # Setup notebook
app.py           # Streamlit web application
faiss_index.index# Saved FAISS index
metadatas.pkl    # Metadata for chunks
```

---

## 🖥️ Usage
1. Upload your **PDF** or **DOCX** documents in the Streamlit UI.
2. Click **"Process & Build DB"** to create the FAISS index.
3. Enter a question in natural language.
4. The app will:
   - Retrieve relevant chunks
   - Generate an answer with context using **Gemma3 LLM**
   - Display retrieved passages and similarity scores

---

## 📊 Example Workflow
- Upload a PDF with research notes
- Ask: *"Summarize the main findings about X?"*
- Get an AI-generated concise answer grounded in the retrieved text

---

## 🔮 Future Improvements
- Support more file formats (TXT, Markdown)
- Add authentication for public sharing
- Allow model selection in the UI
- Persist FAISS index across sessions

---

## 🙌 Acknowledgements
- [Ollama](https://ollama.com/) for embedding & generation
- [FAISS](https://github.com/facebookresearch/faiss) for vector search
- [Streamlit](https://streamlit.io/) for the web UI
