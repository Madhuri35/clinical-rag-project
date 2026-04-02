Step 1: Go to Your RAG Project Folder
cd your_rag_project
Step 2: Create New Virtual Environment
python -m venv rag_env

This creates:
rag_env/

Step 3: Activate the Environment
rag_env\Scripts\activate

Step 4: Connect VS Code to This Env
choose Interpreter

Press Ctrl + Shift + P
Type: Python: Select Interpreter
Select:rag_env\Scripts\python.exe
step5:pip install langchain langchain-community langchain-huggingface chromadb sentence-transformers pandas

from langchain_community.vectorstores import Chroma
from langchain_huggingface import HuggingFaceEmbeddings

Step 6: Upgrade pip
Step 7: Install RAG Required Libraries
Step : Add API Key(Optional but recomended)
Step 8: Verify Everything
Step 9: Save Dependencies

RAG Step 1: Load Your Clinical CSV
👉 Load your CSV
👉 Convert it into documents (LangChain format)

Step 1.1: Install one extra package
pip install langchain-community

Step 1.2: Sample Clinical CSV

Step 1.3: Python Code to Load CSV
rag_pipeline.py


ingest.py:

import pandas as pd
from langchain.schema import Document

# Load CSV
df = pd.read_csv("clinical_data.csv")

# Convert rows to documents
documents = []

for _, row in df.iterrows():
    content = f"""
    Patient Name: {row['patient_name']}
    Diagnosis: {row['diagnosis']}
    Notes: {row['notes']}
    """
    
    doc = Document(
        page_content=content,
        metadata={"id": row["id"]}
    )
    
    documents.append(doc)

print(f"Loaded {len(documents)} documents")
print(documents[0])

What this does?
Reads CSV using pandas
Converts each row → LangChain Document
Stores:
page_content → text for embedding
metadata → useful for filtering later

Output Example:
Loaded 2 documents
Document(page_content="Patient Name: John Doe...", metadata={'id': 1})


pip install langchain chromadb sentence-transformers pandas numpy

pip install pandas numpy chromadb langchain-1.2.17 sentence-transformers openai

query.py:

1.Load the Chroma vector store
2.Initialize a local LLM
3.Create RetrievalQA chain
4.Ask a query