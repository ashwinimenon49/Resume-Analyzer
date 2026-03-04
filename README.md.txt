# 📄 Resume Analyzer Automation using n8n + Docker + AI

## 🚀 Project Overview

This project is an automated Resume Analyzer built using n8n and Docker.  
It automatically processes resumes received via email, extracts resume content from PDF files, analyzes it using an AI model, and sends structured feedback back to the sender.

The entire system runs inside a Docker container and follows an event-driven workflow architecture.

---

## 🏗 Architecture Overview

Gmail Trigger → File Extraction → Text Processing → AI Agent (Groq LLM) → Email Response

---

## 🔍 Key Features

- 📩 Automatic Gmail Trigger
- 📎 Resume file extraction (PDF/Text)
- 🧠 AI-powered resume evaluation
- 📊 Structured feedback generation
- 📤 Automated email response
- 🐳 Fully containerized using Docker

---

## 🛠 Tech Stack

- n8n (Workflow Automation)
- Docker
- Gmail API
- Groq Chat Model (LLM)
- JavaScript (Data Processing Nodes)

---

## ⚙️ Setup & Installation

### 1️⃣ Prerequisites

- Docker installed on your system

### 2️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/resume-analyzer-n8n.git
cd resume-analyzer-n8n