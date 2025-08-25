# 📂 RAG Q&A LangChain App

A Retrieval-Augmented Generation (RAG) application built with LangChain and Google's Gemini AI that allows you to upload documents and ask questions about their content.

## 🤖 What is RAG?

RAG (Retrieval-Augmented Generation) combines a knowledge base with a large language model to provide accurate, context-aware answers. Instead of relying solely on pre-trained knowledge, the system retrieves relevant information from your documents and uses it to generate precise responses.

## ✨ Features

- **Multi-format Support**: Upload PDF, TXT, or DOCX files
- **Intelligent Document Processing**: Automatically splits documents into optimized chunks
- **Semantic Search**: Uses advanced embeddings to find relevant content
- **Source Attribution**: Shows which parts of your document were used to generate answers
- **Interactive Web Interface**: Clean and user-friendly Streamlit interface

## 🏗️ How It Works

1. **Document Upload**: Upload your PDF, TXT, or DOCX file
2. **Text Splitting**: Large documents are broken into smaller, manageable chunks
3. **Embeddings**: Each chunk is converted into vector representations for semantic understanding
4. **Vector Storage**: Embeddings are stored in a FAISS database for fast retrieval
5. **Query Processing**: When you ask a question, the system finds the most relevant chunks
6. **Answer Generation**: Gemini AI generates responses based on retrieved context

## 🚀 Usage

1. Run the application:
   ```bash
   streamlit run app.py
   ```

2. Upload a document using the file uploader

3. Wait for the document to be processed (you'll see a success message)

4. Ask questions about your document in the text input field

5. Click "Get Answer" to receive AI-generated responses with source citations

## 📋 Requirements

Create a `.env` file in your project directory with your Google API key:

```
GOOGLE_API_KEY=your_google_api_key_here
```

## 🔧 Technical Stack

- **Frontend**: Streamlit
- **LLM**: Google Gemini 2.5 Flash
- **Embeddings**: Google Generative AI Embeddings
- **Vector Database**: FAISS
- **Document Processing**: LangChain loaders
- **Framework**: LangChain

## 📄 Supported File Types

- **PDF**: Multi-page PDF documents
- **TXT**: Plain text files
- **DOCX**: Microsoft Word documents

## 💡 Example Questions You Can Ask

- "What is the main topic of this document?"
- "Summarize the key points mentioned"
- "What does the document say about [specific topic]?"
- "Find information related to [keyword]"

## 🎯 Key Benefits

- **Accurate Responses**: Grounded in your actual document content
- **Source Transparency**: See exactly which parts of your document were used
- **Fast Processing**: Efficient vector search and retrieval
- **Easy to Use**: Simple upload-and-ask interface
- **Scalable**: Works with documents of various sizes
