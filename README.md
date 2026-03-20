📚 Semantic Book Recommendation System
AI-powered recommendation system using semantic search, embeddings, and emotion-based filtering.


📌 Overview

This project builds a context-aware book recommendation system that understands the meaning of user queries instead of relying on keyword matching.
It leverages transformer-based embeddings + vector similarity search to deliver highly relevant results.


🧠 Key Concepts Used
Semantic Search
Vector Embeddings
Similarity Search (Cosine Distance)
Emotion-based Recommendation
Retrieval-Augmented Systems


⚙️ Tech Stack
Language: Python
Libraries: Hugging Face Transformers, LangChain
Vector Database: ChromaDB
Interface: Gradio


🧩 System Architecture
User Input
   ↓
Text Embedding (Hugging Face)
   ↓
Vector Storage (ChromaDB)
   ↓
Similarity Search
   ↓
Filtered Results (Emotion-Based)
   ↓
Gradio UI Output


✨ Features
Semantic understanding of user queries
Emotion-based filtering (6 categories)
Fast vector similarity search
Interactive UI with real-time results


📊 Dataset
7,000+ books dataset
Preprocessed for embedding generation
Stored as vector representations


🚀 Getting Started
git clone https://github.com/pawani01/semantic_book_recommendation.git
cd semantic_book_recommendation
pip install -r requirements.txt
python app.py


📈 Improvements Over Traditional Systems
| Traditional Systems  | This Project             |
| -------------------- | ------------------------ |
| Keyword-based search | Semantic understanding   |
| Low relevance        | High contextual accuracy |
| Static filtering     | Emotion-based filtering  |


🔮 Future Scope
Personalized recommendations
Cloud deployment (AWS/GCP)
Hybrid recommendation systems
Advanced UI with React


👩‍💻 Author
  Pawani Yadav
LinkedIn: https://linkedin.com/in/pawani-yadav-b44309279
GitHub: https://github.com/pawani01
