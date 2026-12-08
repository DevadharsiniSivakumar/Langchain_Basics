# PDF Semantic Search with LangChain & FAISS

A Python application that extracts text from a PDF document, splits it into manageable chunks, generates vector embeddings using HuggingFace models, and performs semantic similarity search using FAISS.

## Features
- **PDF Text Extraction:** Loads and parses multi-page PDF files using `PyPDFLoader`.
- **Smart Text Chunking:** Splits extracted text into overlapping chunks using `RecursiveCharacterTextSplitter` to preserve context.
- **Vector Embeddings:** Converts text chunks into dense vector representations using `HuggingFaceEmbeddings` (`sentence-transformers/all-mpnet-base-v2`).
- **Fast Similarity Search:** Indexes vectors in `FAISS` and retrieves the most relevant passage for any user query via an interactive CLI loop.

## Project Structure
```text
├── main.py                # Main application script
├── requirements.txt       # Python dependencies
├── Beauty_dataset.pdf     # Sample input PDF document
├── .gitignore             # Ignored files and virtual environment
└── README.md              # Project documentation