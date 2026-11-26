# Design and Implementation of a Multidocument Retrieval Agent Using LlamaIndex

### AIM:
To design and implement a multidocument retrieval system that extracts information from three PDF documents, retrieves relevant content, and generates answers using the Groq API.

### PROBLEM STATEMENT:
Reading and searching multiple PDF documents manually is time-consuming. It is difficult to find relevant information and compare content across different documents. This experiment uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from multiple PDFs and generate accurate answers.

### DESIGN STEPS:

#### STEP 1: PDF Extraction and Text Chunking
- Install the required Python libraries.
- Configure the Groq API key.
- Load three PDF documents.
- Extract text from each PDF using PyMuPDF.
- Split the extracted text into smaller chunks using LangChain Text Splitter.
- Preserve PDF filenames and page numbers.

#### STEP 2: Embedding Generation and FAISS Indexing
- Generate text embeddings using Hugging Face Sentence Transformers.
- Use the `all-MiniLM-L6-v2` embedding model.
- Store the embeddings in a FAISS vector database.
- Create a single index for all three PDF documents.

#### STEP 3: Information Retrieval and Answer Generation
- Accept a question from the user.
- Convert the question into an embedding.
- Retrieve the top 5 relevant text chunks using FAISS.
- Send the retrieved information to the Groq API.
- Generate answers based on the PDF content.
- Display the answer along with source filenames and page numbers.

### PROGRAM:
The experiment is implemented using Python in the Jupyter Notebook `Multi_PDF_RAG.ipynb`.

The program uses PyMuPDF for PDF extraction, LangChain for text chunking, Hugging Face for embeddings, FAISS for vector search, and Groq API for answer generation.

### OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ab06b8ee-c335-414a-93d4-a72291939c94" />


### RESULT:
Thus, the multidocument retrieval system was successfully implemented using Python, FAISS, Hugging Face embeddings, and Groq API. It retrieves relevant information from three PDF documents and generates answers with source references.
