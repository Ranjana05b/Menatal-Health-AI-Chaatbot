# AI-Powered Mental Health Chatbot with Persistent Memory
📌 Project Overview

This project is an AI-powered chatbot designed to provide supportive, context-aware conversations for mental health assistance. It leverages Large Language Models (LLMs) with FAISS-based vector database memory to retain user-specific context across sessions, ensuring personalized and continuous interactions.

The chatbot is built to simulate empathetic, solution-oriented responses and demonstrates how conversational AI can be applied in mental health support systems.

## 🚀 Features

💬 Context-Aware Conversations – Stores and recalls user history using FAISS persistent memory.

🔑 User-Specific Memory – Maintains personalized responses for individual users.

🧠 LLM Integration – Uses state-of-the-art language models to generate empathetic and supportive responses.

⚡ Fast Retrieval – Implements vector similarity search for quick context recall.

🛠️ Modular Design – Clean separation of API logic (app.py) and memory management (memory.py).

🌐 Deployable – Can be deployed on platforms like Render, Vercel, or AWS for real-world use.

## 🛠️ Tech Stack

Programming Language: Python

Framework: Flask

LLM Provider: Cohere (can be replaced with OpenAI or others)

Database (Memory Storage): FAISS (Facebook AI Similarity Search)

Vector Embeddings: Sentence Transformers / Cohere Embeddings

Version Control: Git, GitHub


## ⚙️ Installation & Setup

## Clone the repository

git clone https://github.com/Ranjana05b/Mental-Health-AI-Chatbot.git

cd Meantal-Health-AI-Chatbot


## Create and activate virtual environment

python -m venv venv

source venv/bin/activate   # Mac/Linux

venv\Scripts\activate      # Windows


## Install dependencies

pip install -r requirements.txt


## Set environment variables

setx COHERE_API_KEY "your_api_key_here"   # Windows

export COHERE_API_KEY="your_api_key_here" # Mac/Linux


## Run the app

python app.py

## 🎯 Use Case

This project showcases how AI and ML can be applied to mental health support by:

Offering users empathetic, continuous conversations.

Demonstrating persistent context management using vector databases.

Serving as a foundation for building more advanced mental health AI assistants.

## 📊 Learning Outcomes

Implemented LLM-based conversational AI.

Gained hands-on experience with FAISS vector search for memory.

Integrated Flask APIs for chatbot communication.

Applied AI/ML concepts in a real-world mental health use case.

## 🔗 Future Improvements

Add authentication system for secure user-specific memory.

Deploy on cloud platforms with monitoring and logging.

Enhance with multi-modal support (text + voice).

Expand with fine-tuned models trained on psychological datasets.

## 🤝 Contributing

Pull requests and suggestions are welcome. Please open an issue first to discuss any major changes.
