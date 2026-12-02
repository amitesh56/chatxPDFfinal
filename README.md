# ChatXPDF – Chat with Your PDFs

ChatXPDF is an AI-powered PDF question-answering application built using Python, Streamlit, and LangChain. It allows users to upload PDF documents and ask questions about their content through a conversational interface.

The application uses OpenAI embeddings and FAISS for semantic search, enabling users to retrieve relevant information from their uploaded documents and receive context-aware answers using an LLM.

## Features

- Upload multiple PDF documents.
- Extract text from PDF files.
- Split extracted text into smaller chunks.
- Generate vector embeddings using OpenAI Embeddings.
- Perform similarity-based retrieval using FAISS.
- Ask questions about uploaded documents.
- Maintain conversational context using ConversationBufferMemory.
- Generate answers using ChatOpenAI.
- Interactive interface built with Streamlit.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | User interface |
| LangChain | LLM application orchestration |
| PyPDF2 | PDF text extraction |
| OpenAI Embeddings | Text vectorization |
| FAISS | Vector indexing and similarity search |
| ChatOpenAI | AI-generated responses |
| ConversationBufferMemory | Conversation history |
| python-dotenv | Environment variable management |

## How It Works

1. **PDF Upload:** Users upload one or more PDF documents through the Streamlit interface.
2. **Text Extraction:** PyPDF2 extracts text from every page of the uploaded PDFs.
3. **Text Chunking:** LangChain CharacterTextSplitter divides the extracted text into chunks of 1,000 characters with 200 characters of overlap.
4. **Embedding Generation:** OpenAI Embeddings converts each text chunk into a numerical vector representation.
5. **Vector Indexing:** FAISS creates an in-memory vector index from the generated embeddings.
6. **Question Retrieval:** When a user asks a question, the retrieval chain searches for relevant document chunks.
7. **Answer Generation:** ChatOpenAI uses the retrieved context and conversation history to generate an answer.
8. **Conversation Management:** ConversationBufferMemory maintains the conversation history.

## Installation

Clone the repository:

```bash
git clone https://github.com/amitesh56/chatxPDFfinal.git
cd chatxPDFfinal
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=your_openai_api_key
```

Run the application:

```bash
streamlit run app.py
```

Replace `app.py` with the actual Python entry-point filename if it differs.

## Project Architecture

The application follows a Retrieval-Augmented Generation (RAG) approach.

- Document processing: PDF extraction and text chunking.
- Embedding generation: Convert text into vector representations.
- Vector retrieval: Find relevant document chunks using FAISS.
- Response generation: Generate answers using an LLM with retrieved context.
- Conversation memory: Preserve chat context across questions.

## Author

Amitesh Yadav

GitHub: https://github.com/amitesh56
