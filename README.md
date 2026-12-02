# ChatXPDF – Chat with Your PDF Using AI

ChatXPDF is an AI-powered PDF question-answering application that allows users to interact with their PDF documents using natural language.

Instead of manually searching through lengthy documents, users can ask questions and receive relevant answers generated using Large Language Models (LLMs).

The project uses **Retrieval-Augmented Generation (RAG)** to retrieve relevant information from PDF documents and provide context-aware responses.

## Features

- Upload and process PDF documents.
- Extract text from PDF files.
- Split extracted text into smaller chunks.
- Ask questions about uploaded PDF documents.
- Generate context-aware responses using OpenAI models.
- Interactive web interface using Streamlit.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Streamlit | User interface |
| LangChain | 
| OpenAI API |
| PyPDF2 | PDF text extraction |
| NumPy | 
| Tokenization |
| python-dotenv | Environment configuration |

## System Architecture

The application follows a Retrieval-Augmented Generation (RAG) workflow.

### Document Processing

1. User uploads a PDF document.
2. Text is extracted from the PDF.
3. Extracted text is divided into smaller chunks.


## RAG Workflow

```text
          PDF Document
                |
                v
         Text Extraction
                |
                v
          Text Splitting
                |
                v
       Generate Embeddings
                |
                v
          FAISS Database
                |
                |
       User Question
                |
                v
       Question Embedding
                |
                v
       Similarity Search
                |
                v
        Relevant Chunks
                |
                v
       OpenAI Language Model
                |
                v
          Final Answer
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/amitesh56/chatxPDFfinal.git

cd chatxPDFfinal
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
```

Never commit API keys or other sensitive credentials to GitHub.

### 5. Run the application

Run the Streamlit application using its actual entry-point filename:

```bash
streamlit run app.py
```

Replace `app.py` if your application uses a different filename.

## Core Concepts Demonstrated

- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Vector Embeddings
- Semantic Search
- Vector Databases
- Document Processing
- Prompt Engineering
- Python Application Development
- API Integration

## Future Improvements

- Support multiple PDF documents.
- Maintain conversation history.
- Add source references for generated answers.
- Improve document retrieval accuracy.
- Support additional document formats.
- Deploy the application to a cloud platform.

## Author

**Amitesh Yadav**

GitHub: [@amitesh56](https://github.com/amitesh56)

Project: [ChatXPDF](https://github.com/amitesh56/chatxPDFfinal)
