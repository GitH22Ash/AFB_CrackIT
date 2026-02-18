# Fake News Detection System – Requirements Document

## 1. Introduction

This document describes the functional and non-functional requirements of the AI-based Fake News Detection System.

The system aims to detect whether a news article or text message is fake or real using machine learning models and provide results via a web application and browser extension.

---

## 2. Functional Requirements

### 2.1 User Input
- The system shall accept:
  - News article URLs
  - Raw text input
  - WhatsApp forwarded messages (pasted text)

### 2.2 Content Extraction
- The system shall extract article content from a given URL.
- The system shall preprocess the extracted text using NLP techniques.

### 2.3 Fake News Detection
- The system shall classify the content as:
  - FAKE
  - REAL
- The system shall provide a confidence score.

### 2.4 Browser Extension
- The extension shall detect when a user opens a news article.
- The extension shall allow one-click credibility checking.
- The extension shall display prediction results in a popup.

### 2.5 Web Application
- The web app shall allow users to submit URL or text.
- The web app shall display prediction results and confidence score.

### 2.6 Logging
- The system shall store prediction logs for analysis.

---

## 3. Non-Functional Requirements

### 3.1 Performance
- Response time should be under 3 seconds.

### 3.2 Scalability
- Backend should support multiple concurrent users.

### 3.3 Security
- All API communication shall use HTTPS.
- User data shall not be stored without consent.

### 3.4 Maintainability
- ML model should be replaceable without affecting frontend.

---

## 4. System Constraints
- Requires internet connectivity.
- Depends on quality of training dataset.
