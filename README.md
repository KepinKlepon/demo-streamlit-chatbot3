
# 💬 LangGraph ReAct Chatbot

An interactive AI chatbot built with Streamlit, LangGraph, and Google's Gemini 2.5 Flash model.

## 📌 Overview

This project implements a conversational AI application using the LangGraph ReAct agent architecture and Google Gemini as its Large Language Model (LLM).

Users can interact with the chatbot through a simple Streamlit interface by providing their own Google AI API key.

## ✨ Features

- Interactive chatbot interface using Streamlit.
- Google Gemini 2.5 Flash integration.
- LangGraph ReAct agent implementation.
- Conversation history management using Streamlit Session State.
- API key input through a password-protected sidebar field.
- Reset conversation functionality.
- Basic error handling for API and configuration issues.

## 🛠️ Tech Stack

- Python
- Streamlit
- LangGraph
- LangChain
- Google Gemini API
- LangChain Google GenAI

## 📂 Project Structure

```text
demo-streamlit-chatbot3/
│
├── README.md
├── requirements.txt
└── streamlit_react_app.py
```

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/KepinKlepon/demo-streamlit-chatbot3.git
cd demo-streamlit-chatbot3
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment:

**macOS / Linux**
```bash
source venv/bin/activate
```

**Windows**
```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

```bash
streamlit run streamlit_react_app.py
```

### 5. Configure Google AI API Key

- Open the application in your browser.
- Enter your Google AI API key in the sidebar.
- Start chatting with the AI assistant.

## 🔑 API Key

Get your Google AI API key from:

https://aistudio.google.com/apikey

Keep your API key private. Do not upload API keys or other credentials to GitHub.

## 🖥️ Application Features

The application provides a simple conversational interface where users can interact with Google's Gemini model.

The sidebar provides API key configuration and conversation reset functionality.

## 👨‍💻 Author

**Kevin Herlangga**

- GitHub: [KepinKlepon](https://github.com/KepinKlepon)
- LinkedIn: [Kevin Herlangga](https://www.linkedin.com/in/kevin-herlangga-1b27b4361/)

---

*Built as a learning project to explore conversational AI, LangGraph, and Google's Gemini models.*
