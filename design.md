# Fake News Detection System – Design Document

## 1. System Overview

The system is designed as a client-server architecture with machine learning integration.

---

## 2. High-Level Architecture

Client Side:
- Browser Extension
- Web Application

Server Side:
- Backend API (FastAPI / Flask)
- NLP Processing Module
- Fake News ML Model
- Database (Logs)

---

## 3. Architecture Flow

1. User provides input (URL / Text).
2. Client sends HTTPS API request to backend.
3. Backend extracts content (if URL).
4. Text is preprocessed using NLP.
5. ML model predicts Fake or Real.
6. Result is returned with confidence score.
7. Output is displayed to user.

---

## 4. Technology Stack

Frontend:
- HTML, CSS, JavaScript
- React.js
- Chrome Extension API

Backend:
- Python
- FastAPI / Flask

Machine Learning:
- Scikit-learn
- TF-IDF Vectorizer
- BERT (optional advanced model)

Database:
- PostgreSQL / MongoDB

Deployment:
- AWS EC2
- Docker

---

## 5. ML Model Design

Input:
- Cleaned text

Processing:
- Tokenization
- Stopword removal
- Vectorization (TF-IDF / Transformer embeddings)

Output:
- Binary classification (Fake / Real)
- Probability score

---

## 6. Security Considerations

- HTTPS communication
- API validation
- Input sanitization
- Rate limiting

---

## 7. Future Improvements

- Multilingual detection
- Image-based fake detection
- Deepfake video detection
- Real-time fact database integration
