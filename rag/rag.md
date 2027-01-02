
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

ChromaDB production vector databases used by real companies.
```
import os
import tempfile
from typing import List

from langchain_community.vectorstores import Chroma

from langchain_huggingface import HuggingFaceEmbeddings

from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_core.documents import Document

def main():
    print("Building Vector Store with Chroma DB")

    embeddings = HuggingFaceEmbeddings(
        model_name="all-MiniLM-L6-v2",
        model_kwargs={"device":"cpu"},
        encode_kwargs={'normalize_embeddings':True}
    )

    print("Embedding model loaded")


    # Sample TechDocs documents
    documents_text = [
        """Remote Work Policy: Employees can work from home up to 3 days per week.
        VPN access required. Core hours 10 AM - 3 PM local time. Manager approval needed.""",

        """Office Benefits: Free lunch on Tuesdays and Thursdays. Gym membership reimbursement
        up to $50/month. Annual learning budget of $2000 for courses and conferences.""",

        """Vacation Policy: 15 days PTO for first year, 20 days after 2 years.
        Sick leave separate - 10 days per year. Holidays follow local calendar.""",

        """Security Guidelines: Two-factor authentication required for all accounts.
        Password changes every 90 days. No sharing of credentials. Report incidents immediately.""",

        """Dress Code: Business casual Monday-Thursday. Casual Fridays allow jeans.
        Client meetings require business formal. Work from home has no dress requirements."""
    ]


    documents = []

    for i, text in enumerate(documents_text):
        doc = Document(
            page_content=text,
            metadata={
                "source": f"handbook_section_{i+1}",
                "type": "policy",
                "id": i,
            }
        )
        documents.append(doc)

    print(f"Processing {len(documents)} documents...")

    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=200,
        chunk_overlap=50
    )

    splits = text_splitter.split_documents(documents)
    print(f"Created {len(splits)} chunks")

    print("\nBuild ChromaDB vector store...")

    with tempfile.TemporaryDirectory() as temp_dir:
        vectorstore = Chroma.from_documents(
            documents=splits,
            embedding=embeddings,
            persist_directory=temp_dir,
            collection_name="techdocs"
        )
    
    print(f"\nVector store created with {vectorstore._collection.count()} vectors")

    print("\nTesting Vector store :")
    print("-"*40)

    test_queries = [
        "Can I work from home?",
        "What's the dress code for Friday?",
        "How many vacation days do I get?"
    ]

    for query in test_queries:
        print(f"\n Query: '{query}'")
        results = vectorstore.similarity_search(query, k=1)
        if results:
            print(f"Best match: {results[0].page_content[:100]}...")
            print(f"Source : {results[0].metadata.get('source','unknown')}")

    
    print("What we built:")
    print("* Production ready database")
    print("* Semantic search capability")
    print("* Metadata for filtering")
    print("* Persistent storage support")
    print("* Ready for RAG applications")


if __name__ == "__main__":
    main()
```

output :
```
Building Vector Store with Chroma DB
Embedding model loaded
Processing 5 documents...
Created 5 chunks

Build ChromaDB vector store...

Vector store created with 5 vectors

Testing Vector store :
----------------------------------------

 Query: 'Can I work from home?'
Best match: Remote Work Policy: Employees can work from home up to 3 days per week.
        VPN access required....
Source : handbook_section_1

 Query: 'What's the dress code for Friday?'
Best match: Dress Code: Business casual Monday-Thursday. Casual Fridays allow jeans.
        Client meetings req...
Source : handbook_section_5

 Query: 'How many vacation days do I get?'
Best match: Vacation Policy: 15 days PTO for first year, 20 days after 2 years.
        Sick leave separate - 10...
Source : handbook_section_3
What we built:
* Production ready database
* Semantic search capability
* Metadata for filtering
* Persistent storage support
* Ready for RAG applications
```

### What is Semantic search

The culmination of everything you have learned, a search system that understands meaning, not just keywords.

* Traditional search : matches exact words(fails 60% of time)
* Semantic search : Understands intent(95% of success rate)

The complete pipeline :
```
User Query: "Can I work from home?"
   |
   \/
Embedding ( Task 1 )
Convert to vector ( 0.2, 0.8, ... )
   |
   \/
Vector Search ( Task 3 )
Find similar vectors in ChromaDB
   |
   \/
Retrieve Chunks
Get relevant document pieces
   |
   \/
Rank & Return
"Remote work policy allows 3 days/week"
```

Why Semantic search wins :
* Understands synonyms : "WFH" = "remote work" = "work from home"
* Cross languages : Works across languages
* Context aware : Understands "java" (coffee) vs "java" (programming)
* Lightning fast : Millisecond responses on millions of docs.

Going to build production ready semantic search engine that tech giants use for documentation, support and knowledge management.

```
import os
import tempfile
from typing import List

from langchain_community.vectorstores import Chroma

from langchain_huggingface import HuggingFaceEmbeddings
from langchain_core.documents import Document

def build_search_engine():
    print("Semantic Search Implementation")
    print("="*40)

    # Initialize embeddings
    embeddings = HuggingFaceEmbeddings(
        model_name="all-MiniLM-L6-v2",
        model_kwargs={"device":"cpu"},
        encode_kwargs={"normalize_embeddings":True}
    )

    # TechDocs complete knowledge base
    knowledge_base = [
        "Remote work policy allows employees to work from home up to 3 days per week with manager approval.",
        "Dress code is business casual Monday-Thursday. Jeans are permitted on Fridays only.",
        "Annual performance reviews happen in December with mid-year check-ins in June.",
        "Health insurance covers employee and dependents with company paying 80% of premiums.",
        "401k retirement plan includes company match up to 6% of salary.",
        "Vacation policy provides 15 days PTO first year, increasing to 20 days after 2 years.",
        "Sick leave is separate from vacation with 10 days allocated annually.",
        "Training budget of $2000 per employee for professional development courses.",
        "Office provides free lunch on Tuesdays and Thursdays for all employees.",
        "Parking is free for all employees in the company garage.",
        "Work hours are flexible but core hours 10 AM to 3 PM are required.",
        "Security policy requires password changes every 90 days and two-factor authentication."
    ]

    # Convert to documents
    documents = [Document(page_content=text, metadata={"id":i}) 
                    for i, text in enumerate(knowledge_base)]
    
    print("Loading documents into Vector store...")

    with tempfile.TemporaryDirectory() as temp_dir:
        vectorstore = Chroma.from_documents(
            documents=documents,
            embedding=embeddings,
            persist_directory=temp_dir
        )

        print("Vector store ready")

        # 1:Set a search query
        search_query = "work from home policy"

        # Set number of results
        k = 3

        print(f"searching for : '{search_query}'")
        print(f"Returning top {k} results")
        print("-"*40)

        # Basic similarity search
        results = vectorstore.similarity_search(search_query,k=k)

        print("Search results")
        for i, doc in enumerate(results, 1):
            print(f"\n{i}. {doc.page_content}")
        
        # Similarity search with scores
        score_threshold = 1.3

        print(f"filtered search (threshold > {score_threshold})")
        print("-"*40)

        results_with_scores = vectorstore.similarity_search_with_score(
            search_query,
            k=5
        )
        relevant_results = [(doc, score) for doc, score in results_with_scores 
                            if score <= score_threshold]
        
        if relevant_results:
            for doc, score in relevant_results[:3]:
                print(f"\n Score: {score:.3f}")
                print(f"{doc.page_content[:100]}...")
        else:
            print("No results above threshold!")
        
        # Advanced search demonstrations
        print("\n Semantic Magic Examples:")
        print("-"*40)

        test_searches = [
            ("Can I bring my dog to work?", "dress code"),  # Should find dress code
            ("How many days off do I get?", "vacation"),     # Should find vacation
            ("retirement savings", "401k")                   # Should find 401k
        ]

        for query, expected_topic in test_searches:
            results = vectorstore.similarity_search(query,k=1)
            found_topic = expected_topic.lower() in results[0].page_content.lower()
            status = "SUCCESS" if found_topic else "FAILURE"
            print(f"{status} '{query}' - Found: {expected_topic}")

    
    print("Achived!")
    print("="*40)
    print("Built a search engine")
    print("Search understands MEANING not keywords")
    print("'work from home' finds 'remote work policy'")
    print("ready for production deployment")

if __name__ == "__main__":
    build_search_engine()
```

output:
```
Semantic Search Implementation
========================================
Loading documents into Vector store...
Vector store ready
searching for : 'work from home policy'
Returning top 3 results
----------------------------------------
Search results

1. Remote work policy allows employees to work from home up to 3 days per week with manager approval.

2. Work hours are flexible but core hours 10 AM to 3 PM are required.

3. Health insurance covers employee and dependents with company paying 80% of premiums.
filtered search (threshold > 1.3)
----------------------------------------

 Score: 0.707
Remote work policy allows employees to work from home up to 3 days per week with manager approval....

 Semantic Magic Examples:
----------------------------------------
FAILURE 'Can I bring my dog to work?' - Found: dress code
SUCCESS 'How many days off do I get?' - Found: vacation
SUCCESS 'retirement savings' - Found: 401k
Achived!
========================================
Built a search engine
Search understands MEANING not keywords
'work from home' finds 'remote work policy'
ready for production deployment
```

### RAG


<img width="1204" height="577" alt="image" src="https://github.com/user-attachments/assets/61b600bf-6a48-47bd-8a76-f4f44bd16617" />

It's possible that instead of searching through the entire 500GB database, AI assistant can fit them into their context window and generate output. This is called RAG.

RAG follows 3 simple steps.
Retrieval - This is how we convert document into embeddings and store them into vector database.
<img width="1204" height="577" alt="image" src="https://github.com/user-attachments/assets/c65a5159-4196-4aca-8389-e370075a988f" />
Here when you search "what's our remote work policy for international employees", the embeddings of this document gets compared with embeddings in the vector database. This is called Semantic search, instead of searching by the static keywords, the meaning and context of the query is searched against the existing dataset.
<img width="1204" height="577" alt="image" src="https://github.com/user-attachments/assets/636e7bc5-0f47-4e03-a83d-83ed9a907fa3" />

Augmented : This refers to the process of injecting the data retrieved from knowledge base into the prompt at runtime.
<img width="1204" height="577" alt="image" src="https://github.com/user-attachments/assets/719366c8-cdee-4bfe-a385-ec343378093f" />

Generation : This refers to the place where AI Assistant generates the response given the semantic relevant data retrieved from vector database. RAG helps to improve the response of LLM beyond it's training data.
<img width="1204" height="577" alt="image" src="https://github.com/user-attachments/assets/2e8e1289-866a-4186-9208-fb7a729db45e" />

Chunk strategy is different for each type of documents that gets stored in RAG. for example legal document chunking different than customer support documents.

RAG Revolution :
Remember your vector databases lab achivement ? 
You built semantic search with 95% accuracy that finds "remote work policy" when someone searches "work from home"

But the CEO wants More...
CEO's new challenge :
"Dont just FIND the document, ANSWER the question! want our system to say 'Yes, you can work 3 days from home' not just show me a policy document!"

Today's Mission: Add AI Generation!
Transform your semantic search into a complete RAG(Retrieval-Augmented Generation) system that:
* RETRIEVES relevant documents( you built this!)
* AUGMENTS with context
* GENERATES perfect answers

Environment setup :
Installing RAG libraries
* chromadb - Vector database(you know this!)
* sentence-transformers - Embedding models
* langchain - RAG framework
* langchain-openai - OpenAI integration for LangChain
* langchain-community - Vector store integrations
* langchain-huggingface - HuggingFace embeddings
* numpy - Vector mathematics

Pre-configured :
* OpenAI API proxy at OPENAI_API_BASE
* Model: gpt-6-luna for generation

What you mastered in Vector Databases Lab:
* Embeddings - Text -> 384D vectors
* ChromaDB - Vector storage & search
* Chunking - Smart text splitting
* Semantic search - 95% accuracy

What's NEW today :
* LLM Integration - gpt-6-luna power
* Context Engineering - Smart context windows
* Prompt templates - RAG magic formulas
* Answer Generation - Complete responses

Understanding Task1 : Foundation for RAG
What You're Building :
* ChromaDB Client: Your vector database to store document embeddings
* Collection: A named container for organizing your TechCorp documents
* Embedding model: Converts text into 384 dimensional vectors for semantic understanding

Key Concept: This creates the infrastructure that RAG needs to store and retrieve document chunks based on meaning, not just keywords. Think of it as building the "brain's memory" where your AI will search for answers!

```
#!/usr/bin/env python3
"""
Task 1: Environment & Vector Store Setup
Bridge your Vector Databases Lab knowledge to create the foundation for RAG
"""

import os
import chromadb
from sentence_transformers import SentenceTransformer

print("🔧 Task 1: Setting up Vector Store for RAG")
print("=" * 50)

# TODO 1: Initialize ChromaDB client for persistent storage
# Hint: Use chromadb.PersistentClient(path="./chroma_db")
client = chromadb.PersistentClient(path="./chroma_db")  # Replace ___ with "./chroma_db"

print("✅ ChromaDB client initialized")

# TODO 2: Create or get collection named "techcorp_rag"
# Hint: Use client.get_or_create_collection(name="techcorp_rag")
collection = client.get_or_create_collection(name="techcorp_rag")  # Replace ___ with "techcorp_rag"

print(f"✅ Collection '{collection.name}' ready")

# TODO 3: Initialize embedding model for 384-dimension vectors
# Hint: Use SentenceTransformer("all-MiniLM-L6-v2")
model = SentenceTransformer("all-MiniLM-L6-v2")  # Replace ___ with "all-MiniLM-L6-v2"

print("✅ Embedding model loaded")

# Test the setup
test_text = "Testing RAG setup"
test_embedding = model.encode(test_text)
print(f"✅ Test embedding created: {len(test_embedding)} dimensions")

# Verify everything works
print("\n" + "=" * 50)
print("🎉 SUCCESS! Your vector store is ready for RAG!")
print(f"   - ChromaDB initialized")
print(f"   - Collection: {collection.name}")
print(f"   - Embedding model: all-MiniLM-L6-v2")
print(f"   - Vector dimensions: {len(test_embedding)}")
print("=" * 50)

# Create marker file
os.makedirs("/root/markers", exist_ok=True)
with open("/root/markers/task1_setup_complete.txt", "w") as f:
    f.write("TASK1_COMPLETE")

print("\n💡 Remember: You learned this in Vector Databases Lab - now applying it for RAG!")
print("\n✅ Task 1 completed!")
```

output :
```
 python task_1_setup_vectorstore.py 
🔧 Task 1: Setting up Vector Store for RAG
==================================================
✅ ChromaDB client initialized
✅ Collection 'techcorp_rag' ready
modules.json: 100%|██████████████████████| 349/349 [00:00<00:00, 2.27MB/s]
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
config_sentence_transformers.json: 100%|██| 116/116 [00:00<00:00, 758kB/s]
README.md: 100%|█████████████████████| 10.5k/10.5k [00:00<00:00, 25.3MB/s]
sentence_bert_config.json: 100%|████████| 53.0/53.0 [00:00<00:00, 463kB/s]
config.json: 100%|███████████████████████| 612/612 [00:00<00:00, 3.64MB/s]
model.safetensors: downloading bytes: ████████████████| 85.0MB, 7.84MB/s  
model.safetensors: reconstructing file: 100%|█| 90.9MB / 90.9MB, 8.60MB/s 
Loading weights: 100%|███████████████| 103/103 [00:00<00:00, 11915.31it/s]
tokenizer_config.json: 100%|█████████████| 350/350 [00:00<00:00, 2.13MB/s]
vocab.txt: 100%|███████████████████████| 232k/232k [00:00<00:00, 82.7MB/s]
tokenizer.json: 100%|███████████████████| 466k/466k [00:00<00:00, 162MB/s]
special_tokens_map.json: 100%|███████████| 112/112 [00:00<00:00, 1.20MB/s]
config.json: 100%|███████████████████████| 190/190 [00:00<00:00, 1.64MB/s]
✅ Embedding model loaded
✅ Test embedding created: 384 dimensions

==================================================
🎉 SUCCESS! Your vector store is ready for RAG!
   - ChromaDB initialized
   - Collection: techcorp_rag
   - Embedding model: all-MiniLM-L6-v2
   - Vector dimensions: 384
==================================================

💡 Remember: You learned this in Vector Databases Lab - now applying it for RAG!

✅ Task 1 completed!

root@controlplane ~/code via 🐍 v3.12.3 (venv) ➜  
```

#### Advanced Chunking for RAG
Evolution from Vector Databases Lab:
Vector Databases Lab Strategy: Fixed 500 chars, 100 char overlap
RAG Strategy: Paragraph-based, semantic boundaries
Smart Chunking visualization:
```
Document: [=========================================]
           ↓ Split by paragraphs
Paragraphs: [Para 1] [Para 2] [Para 3] [Para 4]
           ↓ Add 20% overlap
Chunks:    [Chunk 1: Para1 + 20%Para2]
           [Chunk 2: 80%Para2 + Para3 + 20%Para4]
           [Chunk 3: 80%Para4 + Para5]
```
Why paragraph-based? Preserves complete thoughts for better context in generation!

#### Smart Document processing

Process TechCorp documents
The below code does the following :
* Split the document text by double newlines
* Calculate the overlap using the overlap ration
* Add metadata using doc_file.name and category_dir.name

Processing /root/techcorp-docs/ (policies, products, support)
```
#!/usr/bin/env python3
"""
Task 2: Smart Document Processing
Implement paragraph-based chunking for better RAG context
"""

import os
import chromadb
from sentence_transformers import SentenceTransformer
from pathlib import Path

print("📄 Task 2: Smart Document Processing")
print("=" * 50)

# Initialize components from Task 1
client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection("techcorp_rag")
model = SentenceTransformer("all-MiniLM-L6-v2")

print("✅ Loaded vector store and embedding model")

def smart_chunk_document(text, overlap_ratio=0.2):
    """
    Smart paragraph-based chunking with overlap
    """
    # TODO 1: Split document into paragraphs
    # Hint: Use text.split("\n\n") to split by double newlines
    paragraphs = text.split("\n\n")  # Replace ___ with "\n\n"

    chunks = []
    for i in range(len(paragraphs)):
        chunk_parts = []

        # Add current paragraph
        chunk_parts.append(paragraphs[i])

        # Add next paragraph overlap if exists
        if i + 1 < len(paragraphs) and overlap_ratio > 0:
            next_overlap = int(len(paragraphs[i+1]) * overlap_ratio)
            if next_overlap > 0:
                chunk_parts.append(paragraphs[i+1][:next_overlap])

        # TODO 2: Calculate overlap characters (20% of previous paragraph)
        # Hint: Use int(len(paragraphs[i-1]) * overlap_ratio)
        if i > 0 and overlap_ratio > 0:
            overlap_chars = int(len(paragraphs[i-1]) * overlap_ratio)  # Replace ___ with overlap_ratio
            if overlap_chars > 0:
                chunk_parts.insert(0, paragraphs[i-1][-overlap_chars:])

        chunk = " ".join(chunk_parts)
        chunks.append(chunk)

    return chunks

# Process documents
doc_dir = Path("/root/techcorp-docs")
total_chunks = 0
docs_processed = 0

for category_dir in doc_dir.iterdir():
    if category_dir.is_dir():
        print(f"\n📂 Processing {category_dir.name}:")

        for doc_file in category_dir.glob("*.md"):
            # TODO 3: Create metadata for document tracking
            # Hint: Use doc_file.name for source, category_dir.name for section
            metadata = {
                "source": doc_file.name,  # Replace ___ with doc_file.name
                "section": category_dir.name  # Replace ___ with category_dir.name
            }

            # Read and process document
            with open(doc_file, "r") as f:
                content = f.read()

            # Chunk the document
            chunks = smart_chunk_document(content)

            # Store chunks in vector database
            for i, chunk in enumerate(chunks):
                chunk_id = f"{category_dir.name}_{doc_file.stem}_chunk_{i}"
                embedding = model.encode(chunk).tolist()

                collection.add(
                    ids=[chunk_id],
                    embeddings=[embedding],
                    documents=[chunk],
                    metadatas=[metadata]
                )
                total_chunks += 1

            docs_processed += 1
            print(f"   ✅ {doc_file.name}: {len(chunks)} chunks")

print("\n" + "=" * 50)
print("🎉 Document Processing Complete!")
print(f"   - Documents processed: {docs_processed}")
print(f"   - Total chunks created: {total_chunks}")
print(f"   - Collection size: {collection.count()}")
print("=" * 50)

# Create marker file
os.makedirs("/root/markers", exist_ok=True)
with open("/root/markers/task2_processing_complete.txt", "w") as f:
    f.write(f"TASK2_COMPLETE:DOCS={docs_processed},CHUNKS={total_chunks}")

print("\n💡 Smart chunking preserves context for better generation!")
print("\n✅ Task 2 completed!")
```

Output :
```
📄 Task 2: Smart Document Processing
==================================================
Loading weights: 100%|███████████████████████████| 103/103 [00:00<00:00, 14088.62it/s]
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
✅ Loaded vector store and embedding model

📂 Processing meeting-notes:
   ✅ q3-planning-meeting.md: 33 chunks
   ✅ product-launch-review.md: 37 chunks

📂 Processing employee-handbook:
   ✅ remote-work-policy.md: 33 chunks
   ✅ pet-policy.md: 18 chunks
   ✅ benefits-overview.md: 27 chunks

📂 Processing products:
   ✅ datasync.md: 7 chunks
   ✅ cloudpro.md: 9 chunks

📂 Processing policies:
   ✅ pet-policy.md: 5 chunks
   ✅ vacation.md: 7 chunks
   ✅ remote-work.md: 7 chunks

📂 Processing support:
   ✅ troubleshooting.md: 11 chunks
   ✅ faq.md: 10 chunks

📂 Processing product-specs:
   ✅ datavault.md: 44 chunks
   ✅ cloudsync-pro.md: 36 chunks

📂 Processing customer-faqs:
   ✅ general-faqs.md: 43 chunks

==================================================
🎉 Document Processing Complete!
   - Documents processed: 15
   - Total chunks created: 327
   - Collection size: 327
==================================================

💡 Smart chunking preserves context for better generation!

✅ Task 2 completed!
```

#### Add AI Generation Power

LLM Configuration :
* Model - gpt-6-luna
* API Base : OPENAI_API_BASE
* API Key : OPENAI_API_KEY

Generation setting for RAG :
* Temparature : 0.3 - Focused, factual answers
* Max tokens : 500 - concise responses
* Top P : 0.9 - Balanced creativity
* System prompt : context aware

RAG Flow Visulization (Part 1) :
User Query : "Can i bring my dog?"
RETRIEVE (Find docs) -> AUGMENT (add context) -> GENERATE(LLM Answer)
Result : "Dogs are allowed on Fridays!"

```
#!/usr/bin/env python3
"""
Task 3: LLM Integration
Configure the AI generation engine using pre-configured OpenAI API
"""

import os
from langchain_openai import ChatOpenAI

print("🤖 Task 3: LLM Integration")
print("=" * 50)

# Get environment variables
api_base = os.getenv("OPENAI_API_BASE")
api_key = os.getenv("OPENAI_API_KEY")

# TODO 1: Initialize LangChain ChatOpenAI client
# Hint: Use ChatOpenAI(api_key=api_key, base_url=api_base, model="gpt-6-luna")
client = ChatOpenAI(
    api_key=api_key,  # Replace ___ with api_key
    base_url=api_base,  # Replace ___ with api_base
    model="gpt-6-luna"  # Replace ___ with gpt-6-luna
)

print("✅ OpenAI client initialized")
print(f"   Using API: {api_base}")

# Test the LLM with a simple generation
def test_generation():
    """Test basic LLM generation"""

    # TODO 2: Set temperature for focused answers
    # Hint: Use 0.3 for deterministic responses
    temperature = 0.3  # Replace ___ with 0.3

    # TODO 3: Set max tokens for concise responses
    # Hint: Use 500 to limit response length
    max_tokens = 500  # Replace ___ with 500

    # Update client with temperature and max_tokens
    client.temperature = temperature
    client.max_tokens = max_tokens

    print(f"\n📝 Testing gpt-6-luna with temperature={temperature}")

    # Create messages for the query
    messages = [
        {"role": "system", "content": "You are a helpful AI assistant."},
        {"role": "user", "content": "What is RAG in AI? Answer in one sentence."}
    ]

    # Generate response using invoke method
    response = client.invoke(messages)
    answer = response.content

    print(f"\n🤖 Test Response: {answer}")

    return True

# Run the test
try:
    success = test_generation()

    print("\n" + "=" * 50)
    print("🎉 LLM Integration Successful!")
    print("   - Model: gpt-6-luna")
    print("   - Temperature: 0.3 (focused)")
    print("   - Max tokens: 500 (concise)")
    print("   - LangChain integration ready for RAG!")
    print("=" * 50)

    # Create marker file
    os.makedirs("/root/markers", exist_ok=True)
    with open("/root/markers/task3_llm_complete.txt", "w") as f:
        f.write("TASK3_COMPLETE:LLM_READY")

except Exception as e:
    print(f"\n❌ Error: {e}")
    print("\n💡 Check that OPENAI_API_BASE and OPENAI_API_KEY are set!")

print("\n💡 LLM ready to generate answers from retrieved context!")
print("\n✅ Task 3 completed!")
```

output :
```
🤖 Task 3: LLM Integration
==================================================
✅ OpenAI client initialized
   Using API: https://api.ai.kodekloud.com

📝 Testing gpt-6-luna with temperature=0.3

🤖 Test Response: RAG (retrieval-augmented generation) is an AI technique that retrieves relevant information from external sources and uses it to generate more accurate, context-aware responses.

==================================================
🎉 LLM Integration Successful!
   - Model: gpt-6-luna
   - Temperature: 0.3 (focused)
   - Max tokens: 500 (concise)
   - LangChain integration ready for RAG!
==================================================

💡 LLM ready to generate answers from retrieved context!

✅ Task 3 completed!

```

The Secret RAG Prompt Formula
System Prompt Template :
"You are techcorp helpful AI assistant. Answer only based on the provided context.If the answer is not in the context, say: 'I dont have that information in the provided documents!'"
```
User Prompt Structure :
```
Context:
  {retrieved_chunk_1}
  {retrieved_chunk_2}
  {retrieved_chunk_3}

Question: {user_query}
Answer
```
Context injection visulization :
Retrieved documents(Top 3) :

```
#!/usr/bin/env python3
"""
Task 4: Prompt Engineering
Build the RAG prompt template that ensures accurate, context-based answers
"""

import os
from langchain_openai import ChatOpenAI

print("📝 Task 4: Prompt Engineering")
print("=" * 50)

# Initialize LangChain ChatOpenAI client
api_base = os.getenv("OPENAI_API_BASE")
api_key = os.getenv("OPENAI_API_KEY")
client = ChatOpenAI(
    api_key=api_key,
    base_url=api_base,
    model="gpt-6-luna",
    temperature=0.3,
    max_tokens=200
)

print("✅ OpenAI client ready")

def create_rag_prompt(context_chunks, user_question):
    """Create the RAG prompt with context and question"""

    # TODO 1: Complete the system prompt for context-based answers
    # Hint: The AI should answer "ONLY" based on provided context
    system_prompt = """You are TechCorp's helpful AI assistant.
Answer ONLY based on the provided context.
If the answer is not in the context, say: 'I don't have that information in the provided documents.'
Be concise and accurate."""  # Replace ___ with "ONLY"

    # TODO 2: Build context section from retrieved chunks
    # Hint: Format each chunk as [Document N] followed by content
    context_text = "Context from TechCorp documents:\n\n"
    for i, chunk in enumerate(context_chunks, 1):
        context_text += f"[Document {i}]\n{chunk}\n\n"  # Replace ___ with chunk

    # TODO 3: Create the user prompt with context and question
    # Hint: Include context_text and user_question
    user_prompt = f"""
{context_text}

Question: {user_question}

Answer:"""  # Replace ___ with user_question

    return system_prompt, user_prompt

# Test the prompt template
def test_prompt_engineering():
    """Test the prompt template with sample data"""

    # Sample retrieved chunks
    test_chunks = [
        "TechCorp allows employees to work remotely up to 3 days per week. Core hours are 10 AM to 3 PM.",
        "Remote work arrangements must be approved by your manager and documented with HR.",
        "VPN is mandatory when accessing company resources from home."
    ]

    test_question = "How many days can I work from home?"

    system_prompt, user_prompt = create_rag_prompt(test_chunks, test_question)

    print("📋 System Prompt:")
    print("-" * 40)
    print(system_prompt)

    print("\n📋 User Prompt (with context):")
    print("-" * 40)
    print(user_prompt[:500] + "..." if len(user_prompt) > 500 else user_prompt)

    # Test with LangChain ChatOpenAI
    messages = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_prompt}
    ]

    response = client.invoke(messages)
    answer = response.content
    print("\n🤖 Generated Answer:")
    print("-" * 40)
    print(answer)

    return True

# Run the test
try:
    success = test_prompt_engineering()

    print("\n" + "=" * 50)
    print("🎉 Prompt Engineering Complete!")
    print("   - System prompt: Context-aware")
    print("   - User prompt: Structured with context")
    print("   - Answer: Based on provided documents")
    print("   - Ready for complete RAG pipeline!")
    print("=" * 50)

    # Create marker file
    os.makedirs("/root/markers", exist_ok=True)
    with open("/root/markers/task4_prompt_complete.txt", "w") as f:
        f.write("TASK4_COMPLETE:PROMPT_READY")

except Exception as e:
    print(f"\n❌ Error: {e}")

print("\n💡 The RAG prompt formula ensures accurate, context-based answers!")
print("\n✅ Task 4 completed!")
```


output :
```
📝 Task 4: Prompt Engineering
==================================================
✅ OpenAI client ready
📋 System Prompt:
----------------------------------------
You are TechCorp's helpful AI assistant.
Answer ONLY based on the provided context.
If the answer is not in the context, say: 'I don't have that information in the provided documents.'
Be concise and accurate.

📋 User Prompt (with context):
----------------------------------------

Context from TechCorp documents:

[Document 1]
TechCorp allows employees to work remotely up to 3 days per week. Core hours are 10 AM to 3 PM.

[Document 2]
Remote work arrangements must be approved by your manager and documented with HR.

[Document 3]
VPN is mandatory when accessing company resources from home.



Question: How many days can I work from home?

Answer:

🤖 Generated Answer:
----------------------------------------
You can work from home up to 3 days per week, with your manager’s approval and the arrangement documented with HR.

==================================================
🎉 Prompt Engineering Complete!
   - System prompt: Context-aware
   - User prompt: Structured with context
   - Answer: Based on provided documents
   - Ready for complete RAG pipeline!
==================================================

💡 The RAG prompt formula ensures accurate, context-based answers!

✅ Task 4 completed!
```

Complete RAG pipeline :
The complete pipeline flow :
* User asks question
* Convert to embedding(384D dimensions)
* Search ChromaDB(semantic similarity)
* Retrieve top 3 chunks(with metadata)
* Build context prompt(system + context + query)
* Generate with LLM(gpt-6-luna)
* Return answer with sources

Complete RAG Animation :
"What are the remote work rules"

\/ Embedding
[0.2, -0.5, 0.8,..]

\/ Vector Search
ChromaDB: Find similar vectors

RETRIEVE Top 3
 * remote-policy.md
 * handbook.md
 * benefits.md

\/ AUGMENT context
System + Context + Query

\/ LLM GENERATE
"Based on TechCorp's remote work policy, you can work remotely up to 3 days per week. Core hours are 10AM to 3PM in your local timezone..."

Sources: remote-policy.md

```
#!/usr/bin/env python3
"""
Task 5: Complete RAG Pipeline
Wire everything together - Retrieve, Augment, Generate!
"""

import os
import chromadb
from sentence_transformers import SentenceTransformer
from langchain_openai import ChatOpenAI

print("🚀 Task 5: Complete RAG Pipeline")
print("=" * 50)

# Initialize all components
client_db = chromadb.PersistentClient(path="./chroma_db")
collection = client_db.get_or_create_collection("techcorp_rag")
model = SentenceTransformer("all-MiniLM-L6-v2")

api_base = os.getenv("OPENAI_API_BASE")
api_key = os.getenv("OPENAI_API_KEY")
client_llm = ChatOpenAI(
    api_key=api_key,
    base_url=api_base,
    model="gpt-6-luna",
    temperature=0.3,
    max_tokens=500
)

print("✅ All components loaded")

def rag_pipeline(user_question):
    """Complete RAG pipeline: Retrieve → Augment → Generate"""

    print(f"\n📝 Question: '{user_question}'")
    print("-" * 50)

    # Step 1: RETRIEVE
    print("1️⃣ RETRIEVE: Converting to embedding...")
    query_embedding = model.encode(user_question).tolist()

    # TODO 1: Perform semantic search to find relevant chunks
    # Hint: Use collection.query(query_embeddings=[...], n_results=3)
    results = collection.query(
        query_embeddings=[query_embedding],  # Replace ___ with query_embedding
        n_results=3  # Replace ___ with 3
    )

    retrieved_chunks = results['documents'][0]
    metadatas = results['metadatas'][0]

    print(f"   ✅ Retrieved {len(retrieved_chunks)} relevant chunks")
    for i, meta in enumerate(metadatas):
        print(f"      - {meta['source']} ({meta['section']})")

    # Step 2: AUGMENT
    print("\n2️⃣ AUGMENT: Building context...")

    # TODO 2: Define system prompt for context-aware answers
    # Hint: Already complete - review the prompt below
    system_prompt = """You are TechCorp's helpful AI assistant.
Answer ONLY based on the provided context.
If the answer is not in the context, say: 'I don't have that information in the provided documents.'"""

    context_text = "Context from TechCorp documents:\n\n"
    for i, chunk in enumerate(retrieved_chunks, 1):
        context_text += f"[Document {i}]\n{chunk}\n\n"

    # TODO 3: Complete the user prompt with question
    # Hint: Add user_question after "Question:"
    user_prompt = f"{context_text}\nQuestion: {user_question}\n\nAnswer:"  # Replace ___ with user_question

    print("   ✅ Context prepared with retrieved documents")

    # Step 3: GENERATE
    print("\n3️⃣ GENERATE: Creating answer...")

    # TODO 4: Create messages for LLM with system and user prompts
    # Hint: Use system_prompt and user_prompt
    messages = [
        {"role": "system", "content": system_prompt},  # Replace ___ with system_prompt
        {"role": "user", "content": user_prompt}     # Replace ___ with user_prompt
    ]

    response = client_llm.invoke(messages)
    answer = response.content

    # TODO 5: Format response with source citations
    # Hint: Use ', '.join(unique_sources) to list sources
    sources = [meta['source'] for meta in metadatas]
    unique_sources = list(set(sources))

    final_response = f"{answer}\n\n📎 Sources: {', '.join(unique_sources)}"  # Replace ___ with unique_sources

    return final_response

# Test the complete pipeline
def test_rag_pipeline():
    """Test with sample questions"""

    test_questions = [
        "Can I bring my dog to the office?",
        "How many vacation days do I get?",
        "What is the remote work policy?"
    ]

    for question in test_questions:
        answer = rag_pipeline(question)
        print("\n" + "=" * 50)
        print("💬 ANSWER:")
        print(answer)
        print("=" * 50)

# Run the test
try:
    # First ensure we have documents in the database
    if collection.count() == 0:
        print("\n⚠️ No documents in database. Please run Task 2 first!")
    else:
        print(f"\n📚 Database has {collection.count()} chunks ready")
        test_rag_pipeline()

        print("\n" + "=" * 50)
        print("🎉 RAG Pipeline Complete!")
        print("   - Retrieval: Semantic search working")
        print("   - Augmentation: Context injection ready")
        print("   - Generation: LLM producing answers")
        print("   - Citations: Sources included")
        print("=" * 50)

        # Create marker file
        os.makedirs("/root/markers", exist_ok=True)
        with open("/root/markers/task5_rag_complete.txt", "w") as f:
            f.write("TASK5_COMPLETE:RAG_PIPELINE_READY")

except Exception as e:
    print(f"\n❌ Error: {e}")

print("\n🎯 You've built a complete RAG system - from search to answers!")
print("\n✅ Task 5 completed!")
```

output :
```
🚀 Task 5: Complete RAG Pipeline
==================================================
Loading weights: 100%|███████████████| 103/103 [00:00<00:00, 15591.08it/s]
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
✅ All components loaded

📚 Database has 327 chunks ready

📝 Question: 'Can I bring my dog to the office?'
--------------------------------------------------
1️⃣ RETRIEVE: Converting to embedding...
   ✅ Retrieved 3 relevant chunks
      - pet-policy.md (employee-handbook)
      - pet-policy.md (policies)
      - pet-policy.md (employee-handbook)

2️⃣ AUGMENT: Building context...
   ✅ Context prepared with retrieved documents

3️⃣ GENERATE: Creating answer...

==================================================
💬 ANSWER:
Yes. Well-behaved dogs are welcome in the office on Fridays.

📎 Sources: pet-policy.md
==================================================

📝 Question: 'How many vacation days do I get?'
--------------------------------------------------
1️⃣ RETRIEVE: Converting to embedding...
   ✅ Retrieved 3 relevant chunks
      - vacation.md (policies)
      - vacation.md (policies)
      - benefits-overview.md (employee-handbook)

2️⃣ AUGMENT: Building context...
   ✅ Context prepared with retrieved documents

3️⃣ GENERATE: Creating answer...

==================================================
💬 ANSWER:
The documents give different amounts: one says full-time employees receive **20 vacation days per year**, while another lists PTO by tenure: **15 days for years 0–2, 20 for years 3–5, and 25 for years 6+**. I can’t determine which applies to you from the provided information.

📎 Sources: benefits-overview.md, vacation.md
==================================================

📝 Question: 'What is the remote work policy?'
--------------------------------------------------
1️⃣ RETRIEVE: Converting to embedding...
   ✅ Retrieved 3 relevant chunks
      - q3-planning-meeting.md (meeting-notes)
      - remote-work-policy.md (employee-handbook)
      - remote-work.md (policies)

2️⃣ AUGMENT: Building context...
   ✅ Context prepared with retrieved documents

3️⃣ GENERATE: Creating answer...

==================================================
💬 ANSWER:
The documents indicate that TechCorp is expanding its remote work benefit and has a hybrid work schedule, but they don’t include the policy details. I don't have that information in the provided documents.

📎 Sources: remote-work.md, remote-work-policy.md, q3-planning-meeting.md
==================================================

==================================================
🎉 RAG Pipeline Complete!
   - Retrieval: Semantic search working
   - Augmentation: Context injection ready
   - Generation: LLM producing answers
   - Citations: Sources included
==================================================

🎯 You've built a complete RAG system - from search to answers!

✅ Task 5 completed!

```

Your AI Evolution Journey

Vector Databases Lab : Found relevant docs - 95% accuracy
RAG Lab : Complete system : Generated answers - Complete AI Q&A
The Transformation :
Before : "Document not found"
Vector Databases Lab: "Found : remote-work-policy.pdf"
Now : "Based on our policy, you can work 3 days from home with core hours 10-3PM"
What you Built
A production ready RAG system that retrieves, augments, and generates! The same technology that powers ChatGPT, Claude and Gemini!
* Smart Chunking
* Semantic Search
* AI Generation
Next adventure. LangGraph - AI Agent orchestration
Build Stateful multi agent systems with decision trees and workflows!
