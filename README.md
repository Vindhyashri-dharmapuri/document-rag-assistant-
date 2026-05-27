# Document QA RAG System 📄🤖

A robust, user-friendly interactive web application that allows users to converse with their documents (PDFs, TXTs) using Retrieval-Augmented Generation (RAG). Built with **Streamlit**, **LangChain**, and powered by **Google Gemini** models.

---

## 🎯 Objectives
- Provide a seamless interface for users to upload personal or business documents.
- Process and understand document content by leveraging embeddings and vector search logic.
- Accurately answer context-specific questions based purely on the uploaded files, reducing AI hallucinations.
- Offer model flexibility by allowing the selection of various generation models such as `gemini-1.5-pro`, `gemini-2.0-flash`, etc.

## 🏛 Architecture
- **Frontend & UI**: Streamlit 🎈
- **LLM Orchestration**: LangChain 🦜🔗
- **Embeddings**: `GoogleGenerativeAIEmbeddings`
- **Vector Database**: FAISS (Facebook AI Similarity Search) 🧠
- **LLM Models**: Google Generative AI (`ChatGoogleGenerativeAI`)
- **Document Loading & Splitting**: `PyPDFLoader`, `TextLoader`, and `RecursiveCharacterTextSplitter`.

### How it Works:
1. **Document Upload**: Users upload `.pdf` or `.txt` files.
2. **Text Processing**: The document is split into smaller, overlapping chunks.
3. **Embeddings & Storage**: These chunks are embedded and mapped locally inside memory using FAISS.
4. **Retrieval**: When a query is made, the system finds the most similar text chunks to construct a context window.
5. **Generation**: The selected Gemini model generates an answer based on the aggregated context.

## 🗂 Project Structure
```text
document-qa-rag-system-master/
├── .env.example              # Template for environment variables
├── Dockerfile                # Docker configuration
├── docker-compose.yml        # Docker compose scripts for easy container spins
├── app.py                    # Main Streamlit application
├── requirements.txt          # Exported dependencies
├── pyproject.toml            # Project configurations and dependencies definition
├── data/                     # Data directory 
├── notebooks/                # Jupyter Notebooks for experimentation
└── uv.lock                   # Lockfile for reproducible builds via UV
```

## ✨ Features
- **Multi-Format Support**: Easily ingest and parse PDF and Text files.
- **Dynamic Model Selection**: Choose between the latest experimental & stable Gemini models via the sidebar UI. 
- **Chat History & Memory**: Remembers past context in the same session.
- **Exporting Options**: Download conversation history locally as a `.txt` file.
- **Persistent AI Customization**: Change API keys dynamically directly from the application UI.
- **Containerization**: Included Dockerfile and Compose setup for independent builds.

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- Google Gemini API Key

### 1. Cloning from Git
```bash
git clone <your-repository-url>
cd document-qa-rag-system-master
```

### 2. Standard Local Installation (Python/pip)
Create a `.env` file from the example or use the UI to input your API key.
```bash
# Create a virtual environment
python -m venv .venv

# Activate the virtual environment
# On Windows:
.venv\Scripts\activate
# On Mac/Linux:
source .venv/bin/activate

# Install requirements
pip install -r requirements.txt

# Run the Streamlit application
streamlit run app.py
```

### 3. Running with Docker Compose
If you prefer running isolated containers, ensure Docker is installed and running.
```bash
# Set your API Key inside the .env file or export it
export GOOGLE_API_KEY="your_api_key_here"

# Build and spin up the container network
docker-compose up --build
```
> The application will automatically serve at `http://localhost:8501`.

---
*Happy Chatting with your Documents!* 📝✨
