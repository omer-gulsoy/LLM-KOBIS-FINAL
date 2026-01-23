# 🚲 KOBIS: Data Analytics & RAG-Based AI Assistant

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![LangChain](https://img.shields.io/badge/LangChain-RAG-green) ![License](https://img.shields.io/badge/License-MIT-lightgrey)

This project presents an end-to-end data analytics and Generative AI (GenAI) pipeline using **Kocaeli Metropolitan Municipality Smart Bicycle Sharing System (KOBIS)** data. 

To bridge the gap between traditional Large Language Models (LLMs) and local, dynamic municipal data, a **RAG (Retrieval-Augmented Generation)** architecture was developed. The result is an "Intelligent Decision Support Assistant" capable of answering natural language queries about bike usage stats, tourism routes, and system regulations with high accuracy.

## 🎯 Project Goal

The primary goal is to process increasing volumes of smart city data and provide instant, accurate answers to decision-makers' questions (e.g., "How many trips were made last month?" or "How do I get to the museum by bike?"). The system integrates over 300,000 rows of 2024 cycling data with institutional PDF guides in a hybrid architecture.

## ✨ Key Features

* **🔍 RAG Architecture:** Reduces model hallucinations (false information) from ~90% to ~30% by grounding answers in retrieved context.
* **📂 Hybrid Data Processing:** Seamlessly integrates structured data (Excel/Log files) and unstructured data (PDF Tourism Guides/Regulations).
* **🧠 Advanced Embedding:** Utilizes the **BGE-M3** model for robust multilingual and semantic vectorization.
* **⚡ High Performance:** Achieves ~0.34s response times using **Llama-3.3-70B** via the Groq API.
* **📊 Vector Database:** Powered by **ChromaDB** for efficient semantic search and indexing.

## 🛠️ Tech Stack & Models

This study was conducted in a Google Colab environment with T4 GPU acceleration.

| Component | Technology / Model | Description |
| :--- | :--- | :--- |
| **Orchestration** | LangChain | RAG chain management |
| **LLM (Main)** | Llama-3.3-70B (Groq) | High speed & accuracy |
| **LLM (Benchmark)** | Mistral-7B, Qwen-2.5, SOLAR | Comparative testing |
| **Embedding** | BGE-M3 | 1024-dimension vector representation |
| **Database** | ChromaDB | Vector storage & retrieval |
| **Data Analysis** | Pandas, Openpyxl | Data cleaning & manipulation |

## 📊 Performance Results

We compared **No-RAG** (Context-less) and **Full-RAG** (Context-Aware) scenarios:

* **Accuracy Boost:** F1 Score increased from **0.25** to **0.88** with the RAG architecture (using Llama-3.3).
* **Hallucination Reduction:** The error rate dropped significantly compared to the base model.
* **Speed:** Reached generation speeds of ~300 tokens/second via Groq API integration.

## 📂 Dataset

The project utilizes data provided by Kocaeli Metropolitan Municipality and open sources:

1.  **Structured Data:** 2024 KOBIS rental logs, station capacities, and meteorological data.
2.  **Documents:** Bicycle usage guides, tourism inventory, and GDPR (KVKK) texts.

## 🚀 Installation & Usage

To run this project locally or on Colab:

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/omer-gulsoy/LLM-KOBIS-FINAL.git](https://github.com/omer-gulsoy/LLM-KOBIS-FINAL.git)
    cd LLM-KOBIS-FINAL
    ```

2.  **Install dependencies:**
    ```bash
    pip install langchain chromadb pandas sentence-transformers groq pdfplumber
    ```

3.  **Set up Environment Variables:**
    * Add your `GROQ_API_KEY` and other necessary credentials.
    * Run the main notebook or Python script.

## 👥 Team & Acknowledgements

* **Developer:** Ömer Hasan GÜLSOY (Kocaeli University, Information Systems Engineering)
* **Advisor:** Assoc. Prof. Dr. Zeynep Hilal KİLİMCİ

Special thanks to **Dr. İsmail GÜLSOY** for his support in data acquisition.

---
*This project was developed for the 2025-2026 Academic Year Deep Learning Course.*
