# Smart AI Assistant

A Flask web app with an AI agent that answers questions and summarizes emails.

> **Note:** This project was built while following [course name / instructor] as a learning project. I'm extending it with my own features (see "What I added" below).

## Features

- **Question answering:** ask the assistant anything and get an AI-generated reply
- **Email summarization:** paste an email and get a short summary
- Simple web interface built with HTML, CSS and JavaScript

## Tech stack

- Python, Flask
- Agno (AI agent framework)
- [Model provider, e.g. OpenAI / Gemini / Groq]
- HTML, CSS, JavaScript

## Setup

1. Clone the repo:
   ```
   git clone https://github.com/linkon1359/smart-ai-assistant.git
   cd smart-ai-assistant
   ```
2. Install the packages:
   ```
   pip install -r requirements.txt
   ```
3. Create a `.env` file in the project folder and add your API key:
   ```
   [YOUR_KEY_NAME]=your_key_here
   ```
   (Use the exact variable name your `main.py` reads, and never commit this file.)
4. Run the app:
   ```
   python main.py
   ```
5. Open `http://127.0.0.1:5000` in your browser.