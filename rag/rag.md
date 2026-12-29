
### RAG 
pinecore and chromadb are popular vector db implemetation. In Vector database, the values are converted into semantic meanings and these are called embeddings.

Mission : Build TechDocs mission search engine.

The problem at TechDocs mission search engine : Company's documentation portal gets 10000 searches daily with 60% failure rate! Users search "reset password" but doc says "password recovery process" - keywords dont match meaning.

Mission : Semantic search
Build a search engine that understands meaning, not just keywords
Before : "work from home" finds nothing
After : "work from home" finds "remote work policy" 
result Search success jumps to 95%

### Environment setup :
sentence-transformers : Embedding models from HuggingFace.
langchain - Abstraction framework.
langchain-community - vector store integrations.
langchain-huggingface - Hugging face integrations.
chromadb - production vector database.
numpy - vector mathematics.

all-mpnet-base-v2 768 dimensions high accuracy
all-minilm-l6-v2 364 dimensions fast

```
cd /root && python3 -m venv venv && source venv/bin/activate
pip install sentence-transformers langchain langchain-community langchain-huggingface chromadb numpy
```

### what are embeddings :
Think of embeddings as a "GPS for meaning" :
* Text gets converted into numbers.
* Similar meaning get similar coordinates
* Computer can now measure "distance" between meanings.

Example : search "forgot my password" becomes [0.2,0.8,0.3,...] (384 numbers)

How do models learn meaning :
Models learn like children learn language
* See "reset password", "change password" and "forgot password".
* Learn these all relate to password problems.
* Assign them similar number patterns.

* "forgot my password" = "account recovery"
* "vacation days" = "PTO" = "annual leave"
* "work from home" = "remote work" = WFH


```
#!/usr/bin/env python3
"""
🧠 Task 1: Embeddings - Teaching Computers to Understand Meaning
"""

import os
from sentence_transformers import SentenceTransformer, util

def main():
    # TODO 1: Initialize model that converts text → meaningful numbers
    # Replace ___ with: "all-MiniLM-L6-v2"
    model = SentenceTransformer("all-MiniLM-L6-v2", local_files_only=True)

    # Scenario: User searching documentation
    query = "forgot my password"

    docs = [
        "Password recovery: Use the 'Reset Password' link on login page",
        "Vacation policy: Request time off 2 weeks in advance",
        "Account security: Enable two-factor authentication",
        "Login help: Contact IT if you cannot access your account"
    ]

    # TODO 2: Convert query and docs to embeddings
    # Replace ___ with: model.encode(query)
    query_emb = model.encode(query)
    # Replace ___ with: model.encode(docs)
    doc_embs = model.encode(docs)

    # TODO 3: Find semantic matches
    # Replace ___ with: util.cos_sim(query_emb, doc_embs)[0]
    scores = util.cos_sim(query_emb, doc_embs)[0]

    print(f"Query: '{query}'\n")
    print("Results (score > 0.3 = relevant):")
    for doc, score in zip(docs, scores):
        marker = "✅" if score > 0.3 else "  "
        print(f"{marker} [{score:.2f}] {doc}")

    print("\n💡 Notice: Found 'Password recovery' and 'Login help'")
    print("   Even though query didn't contain those exact words!")

    os.makedirs("/root/markers", exist_ok=True)
    open("/root/markers/task1_embeddings_complete.txt", "w").write("DONE")

if __name__ == "__main__":
    main()
```

output :
```
python3 task_1_understanding_embeddings.py 
Loading weights: 100%|███████████████| 103/103 [00:00<00:00, 12964.03it/s]
Query: 'forgot my password'

Results (score > 0.3 = relevant):
✅ [0.56] Password recovery: Use the 'Reset Password' link on login page
   [0.07] Vacation policy: Request time off 2 weeks in advance
✅ [0.31] Account security: Enable two-factor authentication
✅ [0.60] Login help: Contact IT if you cannot access your account

💡 Notice: Found 'Password recovery' and 'Login help'
   Even though query didn't contain those exact words!
```

In above "forgot password" finds "password recovery" - semantic magic.

### Why Chunk documents :
Large documents must be split into smaller pieces for embedding. But we need to be smart about it.

The Overlap Strategy :
Chunk with overlap preserves context:

```
Document: [=========================================]
Chunk 1:  [==========]
Chunk 2:       [==========]
Chunk 3:            [==========]
          ^^^^ Overlap preserves context!
```
Optimal settings :
Chunk size : 500 characters (balanced)
Overlap : 100 characters 
Result : 40% better retrieval accuracy.

LangChain's intelligent RecursiveCharacterTextSplitter() handles this intelligently, respecting sentence boundaries.

```
#!/usr/bin/env python3
"""
📄 Task 2: Document Processing with Smart Chunking
Learn how to split documents intelligently for vector embedding.
"""

import os
from typing import List

# TODO 1: Import the text splitter
# Replace ___ with: RecursiveCharacterTextSplitter
from langchain_text_splitters import RecursiveCharacterTextSplitter

def process_documents():
    print("📄 Task 2: Smart Document Chunking")
    print("=" * 55)

    # Sample company documentation
    long_document = """
    TechDocs Employee Handbook

    Chapter 1: Remote Work Policy

    Our company embraces flexible work arrangements to support work-life balance.
    Employees are permitted to work remotely up to 3 days per week, provided they
    maintain regular communication with their team and meet all performance expectations.
    Remote work requires manager approval and must not impact team collaboration or
    customer service quality.

    To work remotely, employees must have a suitable home office setup with reliable
    internet connection, appropriate workspace, and necessary equipment. The company
    provides a one-time stipend of $500 for home office setup. VPN access is mandatory
    for accessing company systems remotely.

    Chapter 2: Communication Guidelines

    Effective communication is essential for remote work success. All employees must
    be available during core hours (10 AM - 3 PM in their local timezone) for meetings
    and collaboration. Slack is our primary communication tool, with response times
    expected within 2 hours during work hours.

    Video calls are encouraged for team meetings to maintain personal connections.
    Camera use is optional but recommended. All meetings should have clear agendas
    and action items documented in our project management system.

    Chapter 3: Performance Management

    Remote work does not change performance expectations. Managers will evaluate
    employees based on deliverables, quality of work, and contribution to team goals
    rather than hours logged. Regular 1-on-1 meetings should continue virtually.
    """

    print(f"📋 Original Document Length: {len(long_document)} characters")
    print("-" * 40)

    # TODO 2 & 3: Configure the text splitter
    splitter = RecursiveCharacterTextSplitter(
        chunk_size=500,      # Replace ___ with: 500
        chunk_overlap=200,   # Replace ___ with: 200
        length_function=len,
        separators=[" "]
    )

    # Split the document
    chunks = splitter.split_text(long_document)

    print(f"\n✂️ Chunking Results:")
    print(f"• Created {len(chunks)} chunks")
    print(f"• Chunk size: ~500 characters")
    print(f"• Overlap: 200 characters\n")

    # Display chunks
    for i, chunk in enumerate(chunks[:3], 1):  # Show first 3 chunks
        print(f"📄 Chunk {i} ({len(chunk)} chars):")
        print("-" * 40)
        print(chunk[:200] + "..." if len(chunk) > 200 else chunk)
        print()

    # Analyze overlap
    if len(chunks) > 1:
        # Find common text between chunk 1 and 2
        overlap_start = chunks[1][:100]
        if overlap_start in chunks[0]:
            print("🔄 Overlap Detection:")
            print("-" * 40)
            print(f"Found overlap: '{overlap_start[:50]}...'")
            print("✅ Context preserved between chunks!")

    # Key insights
    print("\n💡 Why Smart Chunking Matters:")
    print("-" * 40)
    print("• Preserves sentence boundaries")
    print("• Maintains context with overlap")
    print("• Optimal for embedding models")
    print("• Improves retrieval accuracy by 40%!")

    # Create completion marker
    os.makedirs("/root/markers", exist_ok=True)
    with open("/root/markers/task2_chunking_complete.txt", "w") as f:
        f.write("COMPLETED")

    print("\n✅ Task 2 completed! Document chunking mastered.")

    return chunks

if __name__ == "__main__":
    chunks = process_documents()
```

output :
```
 python task_2_document_processing.py 
📄 Task 2: Smart Document Chunking
=======================================================
📋 Original Document Length: 1607 characters
----------------------------------------

✂️ Chunking Results:
• Created 5 chunks
• Chunk size: ~500 characters
• Overlap: 200 characters

📄 Chunk 1 (489 chars):
----------------------------------------
TechDocs Employee Handbook

    Chapter 1: Remote Work Policy

    Our company embraces flexible work arrangements to support work-life balance.
    Employees are permitted to work remotely up to 3 da...

📄 Chunk 2 (497 chars):
----------------------------------------
performance expectations.
    Remote work requires manager approval and must not impact team collaboration or
    customer service quality.

    To work remotely, employees must have a suitable home o...

📄 Chunk 3 (498 chars):
----------------------------------------
The company
    provides a one-time stipend of $500 for home office setup. VPN access is mandatory
    for accessing company systems remotely.

    Chapter 2: Communication Guidelines

    Effective c...

🔄 Overlap Detection:
----------------------------------------
Found overlap: 'performance expectations.
    Remote work requires...'
✅ Context preserved between chunks!

💡 Why Smart Chunking Matters:
----------------------------------------
• Preserves sentence boundaries
• Maintains context with overlap
• Optimal for embedding models
• Improves retrieval accuracy by 40%!

✅ Task 2 completed! Document chunking mastered.
```


### Understanding Vector stores
Vector stores are specialized databases designed to :
* Store embeddings efficiently
* Find similar vectors lightning fast
* Scale to millions of documents
* Attach metadata for filtering

How Vector search works
* Document -> Embedding -> Store in DB
* Query -> Embedding -> Find similar
* Return top k results(by cosine similarity)

Example :
```
Query: "remote work policy" [0.2, 0.8, ...]
 |
 \/
Finds: "work from home guidelines" [0.21, 0.79, ...]

98% similar!
```

Why Chromadb :
* No Cloud dependency
* Production ready : used by real companies
* Simple API : 5 lines to get started
* Metadata filtering : Search by tags, dates, categories.

Key Insight : 
ChromaDB + Embeddings = Your documents become semantically searchable in milliseconds!


### Build Vector Store
Create Chromadb with LangChain
