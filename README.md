# Knowledge-Factory-Day-2
Multi-Turn Chatbot project

# Multi-Turn Chatbot Using Python and Groq API

## 📌 Project Overview

This project is a simple multi-turn chatbot built using Python and the Groq API. It allows users to interact with an AI assistant through a continuous conversation.

Unlike a single-turn chatbot, this chatbot remembers previous messages during the session and uses the conversation history to provide more relevant responses.

The chatbot is designed to act as a patient Python assistant that answers questions clearly and concisely.

## 🚀 Features

- Supports multi-turn conversations.
- Maintains conversation history.
- Uses Groq API for AI-powered responses.
- Provides clear and concise answers.
- Allows users to exit the chatbot by typing `exit`.
- Uses environment variables to securely manage API keys.

## 🛠️ Technologies Used

- **Python** – Programming language.
- **Groq SDK** – Connects the application to Groq's AI models.
- **python-dotenv** – Loads environment variables from a `.env` file.
- **GPT-OSS-120B** – Language model used to generate responses.

## 📂 Project Structure

```text
Multi-Turn-Chatbot/
│
├── chatbot.py
├── .env
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <your-repository-link>
```

### 2. Navigate to the Project Folder

```bash
cd Multi-Turn-Chatbot
```

### 3. Install Required Libraries

```bash
pip install groq python-dotenv
```

### 4. Configure the API Key

Create a `.env` file in your project directory and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from: https://console.groq.com/keys

**Note:** Never share your API key or upload your `.env` file to GitHub.

### 5. Run the Chatbot

```bash
python chatbot.py
```

## 💻 How It Works

1. Loads environment variables using `load_dotenv()`.
2. Initializes the Groq client.
3. Sets a system message to define the chatbot's behaviour.
4. Accepts user input continuously.
5. Stores user messages in the conversation history.
6. Sends the complete conversation history to the Groq API.
7. Receives and displays the AI-generated response.
8. Stores the assistant's response for future conversation context.
9. Ends the session when the user types `exit`.

## ⚙️ Model Configuration

The chatbot uses the following parameters:

| Parameter | Value | Purpose |
|---|---|---|
| Model | openai/gpt-oss-120b | Generates AI responses |
| max_tokens | 500 | Limits response length |
| temperature | 0.7 | Controls response creativity |
| top_p | 0.9 | Controls response diversity |

## ▶️ Sample Output

```text
>>> Hello!

Hello! How can I help you with Python today?

>>> What is Python?

Python is a high-level programming language
known for its simplicity and readability.

>>> What are its applications?

Python is used in web development, AI,
machine learning, automation, and data science.

>>> exit

Chat ended!
```

## 🎯 Learning Outcomes

Through this project, I learned:

- How to integrate the Groq API with Python.
- How to use the Groq SDK for chat completions.
- How multi-turn conversations work.
- How to maintain conversation history using lists and dictionaries.
- How system, user, and assistant roles work.
- How temperature, top_p, and max_tokens influence AI responses.
- How to manage API keys using environment variables.

## 🔮 Future Improvements

- Add a graphical user interface (GUI).
- Implement conversation history storage.
- Add support for multiple AI models.
- Include error handling and API rate-limit management.
- Add a conversation reset option.

## 👩‍💻 Author

Developed as a learning project to understand multi-turn conversations, Python integration, and Large Language Models (LLMs).
