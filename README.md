# 📚 Semantic Book Recommendation System

> AI-powered book recommendation system using **semantic search, embeddings, and emotion-based filtering**

---

## 🎯 Overview

Built a context-aware recommendation system that understands the **meaning of user queries** instead of relying on keyword matching.

Uses **transformer-based embeddings + vector similarity search** to deliver highly relevant results.

---

## 🛠️ Tech Stack

* **Language:** Python
* **Libraries:** Hugging Face Transformers, LangChain
* **Database:** ChromaDB (Vector DB)
* **UI:** Gradio

---

## ✨ Features

* 🔍 Semantic search using embeddings
* 😊 Emotion-based filtering (6 categories)
* ⚡ Fast vector similarity search
* 🎯 Context-aware recommendations

---

## 🧠 How It Works


User Query
   ↓
Text → Embeddings (Hugging Face)
   ↓
Stored in ChromaDB (Vector DB)
   ↓
Similarity Search (Cosine Distance)
   ↓
Emotion Filter Applied
   ↓
Results displayed via Gradio UI



## 📊 Dataset

* 7,000+ books
* Converted into vector embeddings
* Optimized for similarity search

---

## 🚀 Run Locally
git clone https://github.com/pawani01/semantic_book_recommendation.git
cd semantic_book_recommendation
pip install -r requirements.txt
python app.py



---
## 📈 Key Improvements

| Traditional Systems  | This Project             |
| -------------------- | ------------------------ |
| Keyword-based search | Semantic understanding   |
| Low relevance        | High contextual accuracy |
| Static filtering     | Emotion-based filtering  |

---

## 🔮 Future Improvements

* Personalized recommendations
* Cloud deployment (AWS/GCP)
* Hybrid recommendation system
* Improved UI with React

---

## 👩‍💻 Author

**Pawani Yadav**

* 🔗 LinkedIn: https://linkedin.com/in/pawani-yadav-b44309279
* 💻 GitHub: https://github.com/pawani01
