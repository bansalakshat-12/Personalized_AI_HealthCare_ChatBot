LUMA – Intelligent Personalized AI Healthcare Chatbot

LUMA is an AI-powered personalized healthcare chatbot designed to assist users with symptom-based disease insights, medical document understanding using Retrieval-Augmented Generation (RAG), and automated X-ray image analysis. The system integrates Large Language Models (LLMs), computer vision, and a web-based interface to deliver an end-to-end intelligent healthcare solution.

Key Features

- AI Chatbot for Symptom Analysis

Conversational healthcare assistant powered by LLMs

Provides disease insights based on user-entered symptoms

Context-aware responses using medical knowledge

-Medical Knowledge using RAG

Upload medical books / documents

Semantic search using vector embeddings

Accurate and grounded answers (reduces hallucinations)

- X-ray Image Analyzer

Upload chest X-ray images

AI-based classification (e.g., Pneumonia vs Normal)

Uses deep learning (CNN-based image models)

- Modern Web Interface

Dark-themed, full-screen responsive UI

Chat interface, image upload, and microphone support

Designed for recruiter & faculty appeal

- User Authentication (Planned / In Progress)

Sign-up & login system

Personalized interaction history

- Tech Stack
Backend

Python

Flask (API & server)

LangChain

Large Language Models (LLMs)

Vector Database (FAISS / Pinecone)

OpenCV

TensorFlow / Keras / PyTorch

Frontend

HTML

CSS (Dark Theme UI)

JavaScript

Machine Learning

NLP for chatbot & document retrieval

CNN for X-ray image classification

RAG (Retrieval-Augmented Generation)

- System Architecture

User interacts via web interface

Chat requests go to Flask backend

LLM + RAG retrieves medical knowledge

X-ray images are processed using CV model

AI-generated insights returned to frontend

- Project Structure
LUMA/
│
├── backend/
│   ├── app.py
│   ├── rag_pipeline.py
│   ├── xray_model.py
│   └── utils/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── models/
│   └── xray_cnn_model.h5
│
├── data/
│   └── medical_documents/
│
├── requirements.txt
└── README.md

- Installation & Setup
1️- Clone the Repository
git clone https://github.com/your-username/luma-healthcare-chatbot.git
cd luma-healthcare-chatbot

2- Create Virtual Environment
conda create -n medichat python=3.10
conda activate medichat

3- Install Dependencies
pip install -r requirements.txt

4️- Run the Flask Server
python app.py

5- Open in Browser
http://127.0.0.1:5000

- Use Cases

Symptom-based disease assistance

Medical document Q&A

Early screening using X-ray images

AI-driven healthcare education

Academic & research demonstration

- Future Enhancements

Doctor recommendation system

Patient health history tracking

Voice-based interaction

Deployment on cloud (AWS/GCP)

Integration with wearable data

MLOps pipeline for continuous model updates

- Why This Project Matters

Combines LLMs + RAG + Computer Vision

Demonstrates end-to-end AI system design

Real-world healthcare application

Strong portfolio project for:

AI Engineer

Machine Learning Engineer

Data Scientist

Applied AI Roles

- Author

Akshat Bansal
B.Tech CSE (AI & ML)
Aspiring AI Engineer

📧 Email: bansalakshat712@gmail.com

📍 Location: Aligarh, India
