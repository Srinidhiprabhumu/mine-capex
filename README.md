# Mining Capital Expenditure RAG System

A complete Retrieval-Augmented Generation (RAG) system that parses mining PDFs, extracts capital expenditure data, and retrieves information using Groq LLM via LangChain.

## 📋 Overview

This system provides an end-to-end pipeline for:

1. **PDF Parsing** - Extract text from mining technical reports
2. **Document Chunking** - Split documents into manageable segments
3. **Embeddings** - Generate semantic embeddings using HuggingFace models
4. **Vector Database** - Store embeddings in Chroma for efficient retrieval
5. **CapEx Extraction** - Pattern-match capital expenditure information
6. **Mine Mapping** - Link mines to their capital expenditure data
7. **RAG Pipeline** - Retrieve relevant chunks and generate answers using Groq LLM

## 🚀 Quick Start

### Prerequisites

- Python 3.10+
- Groq API key (get from https://console.groq.com/keys)
- Virtual environment (genai_env is already set up)

### Installation

1. **Activate Virtual Environment**
   ```powershell
   cd c:\Users\srinidhi.prabhu\Downloads\genai_assesment
   genai_env\Scripts\Activate.ps1
   ```

2. **Install Dependencies**
   ```powershell
   pip install -r requirements.txt
   ```

3. **Configure Groq API Key**
   ```powershell
   # Copy the example file
   Copy-Item .env.example .env
   
   # Edit .env and add your Groq API key
   # GROQ_API_KEY=your_actual_key_here
   ```

4. **Run the Notebook**
   ```powershell
   jupyter notebook main.ipynb
   ```

## 📁 Project Structure

```
genai_assesment/
├── main.ipynb                  # Main RAG system notebook
├── requirements.txt            # Python dependencies
├── .env.example               # Environment variables template
├── README.md                  # This file
├── delta_sample/              # Mining PDF documents
│   ├── 22-Loulo.pdf
│   ├── antofagasta-2022-ara.pdf
│   ├── Ity_Technical_Rpt.pdf
│   ├── LIOTechRpt20.pdf
│   ├── TR-Candelaria-20230222.pdf
│   ├── TR-Eagle-20230222.pdf
│   └── TR-Neves-Corvo-20230222.pdf
├── vector_db/                 # Chroma vector database (created on first run)
├── rag_system_summary.json    # System statistics (created after running)
└── genai_env/                 # Virtual environment
```

## 🔧 System Components

### 1. PDF Parser
- Extracts text from all PDFs in `delta_sample/`
- Returns dictionary mapping filename to extracted text
- Handles multiple pages per PDF

### 2. Document Chunker
- Uses `RecursiveCharacterTextSplitter` for intelligent splitting
- Default: 1000 characters per chunk with 200 character overlap
- Preserves context by overlapping chunks

### 3. Embedding Generator
- Model: `all-MiniLM-L6-v2` (384-dimensional embeddings)
- Lightweight and fast for CPU execution
- Normalized embeddings for cosine similarity

### 4. Vector Database
- **Storage**: Chroma persistent database in `vector_db/`
- **Collection**: mining_capex
- **Retrieval**: Similarity search with k=5 top results

### 5. CapEx Pattern Extractor
- Regex patterns for detecting capital expenditure mentions
- Searches for:
  - "capital expenditure"
  - "capex"
  - "capital investment"
  - "capital spending"
  - Similar variations

### 6. Mine Mapper
- Maps mine names to their capital expenditure data
- Links documents to friendly mine names:
  - 22-Loulo → Loulo Mine
  - antofagasta-2022-ara → Antofagasta
  - Ity_Technical_Rpt → Ity Mine
  - LIOTechRpt20 → Liomonotito Mine
  - TR-Candelaria-20230222 → Candelaria Mine
  - TR-Eagle-20230222 → Eagle Mine
  - TR-Neves-Corvo-20230222 → Neves-Corvo Mine

### 7. RAG Chain
- **Provider**: Groq
- **Model**: mixtral-8x7b-32768 (or llama2-70b-4096)
- **Temperature**: 0 (deterministic)
- **Chain Type**: "stuff" (combine all retrieved documents)
- **Max Tokens**: 2048

## 🧠 How It Works

### Data Flow

```
PDFs in delta_sample/
    ↓
Text Extraction (PyPDF2)
    ↓
Document Chunking (RecursiveCharacterTextSplitter)
    ↓
Embeddings Generation (HuggingFace all-MiniLM-L6-v2)
    ↓
Vector Storage (Chroma)
    ↓
CapEx Pattern Extraction (Regex)
    ↓
Mine Mapping (Linking to friendly names)
    ↓
Retrieval (Similarity Search)
    ↓
LLM Response (Groq + LangChain)
```

### Query Flow

```
User Query
    ↓
Similarity Search in Vector DB (top 5 chunks)
    ↓
Retrieve Relevant Chunks
    ↓
Format Prompt with Context
    ↓
Send to Groq LLM
    ↓
Generate Answer with Mine References
    ↓
Return Results to User
```

## 📊 Running the System

### Cell-by-Cell Execution

The notebook is organized into 14 sections:

1. **Setup and Environment** - Configure paths and load environment variables
2. **Import Libraries** - Load all required packages
3. **Parse PDFs** - Extract text from mining reports
4. **Chunk Documents** - Split into manageable segments
5. **Generate Embeddings** - Create semantic representations
6. **Store in Vector DB** - Persist embeddings in Chroma
7. **Extract CapEx** - Find capital expenditure mentions
8. **Map to Mines** - Link data to mine names
9. **Setup Retriever** - Configure similarity search
10. **Initialize Groq LLM** - Set up language model
11. **Build RAG Chain** - Create retrieval+generation pipeline
12. **Test System** - Run sample queries
13. **Interactive Mode** - Query interface for testing
14. **Summary Statistics** - Display system metrics

### Sample Queries

```python
# In the notebook, test with these queries:
"What is the capital expenditure for the mines?"
"How much is being spent on capital investments?"
"What are the CapEx values mentioned in the documents?"
"Tell me about the capital investment for Antofagasta"
"Which mine has the highest capital expenditure?"
```

## 🔑 Environment Variables

**Required:**
- `GROQ_API_KEY` - Your Groq API key from https://console.groq.com/keys

**Optional:**
- `GROQ_MODEL` - LLM model selection (default: mixtral-8x7b-32768)

## 📈 System Output

After running all cells, you'll get:

1. **Extracted CapEx Data**
   - Number of CapEx entries found per mine
   - Capital expenditure values and contexts

2. **Vector Database**
   - ~2000-5000 document chunks (depending on PDFs)
   - 384-dimensional embeddings
   - Persistent storage in `vector_db/`

3. **Mine Mapping**
   - 7 mines with linked CapEx data
   - Total CapEx entries by source

4. **LLM Responses**
   - Contextual answers about capital expenditure
   - Source attribution (which mine/chunk)
   - Mine-specific CapEx information

5. **Summary Statistics** (`rag_system_summary.json`)
   - PDF processing stats
   - Chunking metrics
   - Vector DB info
   - CapEx extraction results
   - Mine mapping overview
   - LLM configuration

## 🛠️ Customization

### Adjust Chunk Size
```python
documents = chunk_documents(pdf_texts, chunk_size=500, chunk_overlap=100)  # Smaller chunks
```

### Change Embedding Model
```python
embeddings = HuggingFaceEmbeddings(
    model_name="all-mpnet-base-v2"  # Larger, more accurate model
)
```

### Modify Retriever K
```python
retriever = vector_store.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 10}  # Return top 10 instead of 5
)
```

### Change LLM Model
```python
llm = ChatGroq(
    model_name="llama2-70b-4096",  # Alternative model
    temperature=0.5,                # Allow some creativity
    max_tokens=4096
)
```

## 🔍 Troubleshooting

### "GROQ_API_KEY not found"
- Create `.env` file in the project root
- Add: `GROQ_API_KEY=your_actual_key`
- Restart the notebook kernel

### "No module named 'langchain'"
```powershell
pip install -r requirements.txt
```

### "Chroma already exists"
- The vector DB will be reused on subsequent runs
- To reset, delete the `vector_db/` folder

### "PDF extraction issues"
- Some PDFs may have different text encoding
- The system handles this gracefully and reports errors
- Check the PDF format (ensure it's not image-based)

## 📚 Dependencies

| Package | Purpose |
|---------|---------|
| PyPDF2 | PDF text extraction |
| langchain | RAG framework and LLM integration |
| langchain-groq | Groq LLM connector |
| langchain-huggingface | HuggingFace embeddings support |
| sentence-transformers | Embedding model loading |
| chromadb | Vector database |
| groq | Groq API client |
| python-dotenv | Environment variable loading |

## 🎯 Features

✅ **Multi-PDF Support** - Process all PDFs in a directory
✅ **Smart Chunking** - Context-preserving document splitting
✅ **Semantic Search** - Find relevant chunks by meaning
✅ **Pattern Extraction** - Identify capital expenditure mentions
✅ **LLM Integration** - Use Groq's fast inference
✅ **Mine Mapping** - Link data to specific mines
✅ **Persistent Storage** - Reuse vector database
✅ **Interactive Queries** - Ask questions in natural language
✅ **Source Attribution** - Know where answers come from
✅ **System Statistics** - Monitor system performance

## 📝 Example Usage

```python
# After running the notebook, you can query:

# Direct retrieval
relevant_chunks = retriever.get_relevant_documents("capital expenditure")

# RAG-powered Q&A
result = qa_chain({"query": "What is the CapEx for Antofagasta?"})
print(result['result'])
print(f"Sources: {result['source_documents']}")

# Mine-specific lookup
for mine, data in mine_capex_mapping.items():
    print(f"{mine}: {data['total_entries']} CapEx entries")
```

## 🤝 Notes

- The system uses free Groq inference - no additional costs beyond API calls
- Vector embeddings are computed once and stored for reuse
- CapEx extraction uses pattern matching - review results for accuracy
- LLM responses are deterministic (temperature=0) for consistency

## 📄 License

This project uses open-source components and is provided as-is.

---

**Created**: April 2026  
**Python Version**: 3.10+  
**Last Updated**: April 17, 2026
#   m i n e _ m a p  
 #   c a p i t a l E x p e n d i t u r e  
 #   m i n e - c a p e x  
 