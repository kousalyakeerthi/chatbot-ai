# Butterfly AI Chatbot

A simple Flask-based chatbot frontend that connects to the OpenAI API.

## Setup

1. Create a Python virtual environment:
   ```bash
   python -m venv venv
   ```
2. Activate the environment:
   - Windows: `venv\Scripts\activate`
   - macOS/Linux: `source venv/bin/activate`
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Create a `.env` file with your OpenAI API key:
   ```env
   OPENAI_API_KEY=your_api_key_here
   ```
5. Run the app:
   ```bash
   python app.py
   ```

## Notes
- The chatbot uses `gpt-4o-mini` via the OpenAI Python SDK.
- Do not commit your `.env` file or API key.
