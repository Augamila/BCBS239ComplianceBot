
# Compliance Assistant Chatbot (Streamlit + Gemini)

A lightweight Streamlit chatbot tailored for compliance analysts. It combines a small in-memory knowledge base with Google Gemini for richer answers.

## Features
- 🧠 Simple keyword retrieval from a built-in knowledge base (BCBS 239, SOX, control testing, AML).
- 🤖 Optional LLM responses via **Gemini** (`gemini-2.5-flash-preview-05-20`).
- 🧰 Zero external databases: great for demos and teaching.
- 📦 Ready to deploy on Streamlit Community Cloud or any Python host.

## Local Setup

1. **Clone & install**
   ```bash
   git clone <your-repo-url>.git
   cd compliance-chatbot
   python -m venv .venv && source .venv/bin/activate  # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

2. **Configure secrets**  
   Create `.streamlit/secrets.toml` and add your Gemini key:
   ```toml
   GEMINI_API_KEY = "your_api_key_here"
   ```
   Alternatively export it as an environment variable:
   - macOS/Linux: `export GEMINI_API_KEY=your_api_key_here`  
   - Windows (PowerShell): `$Env:GEMINI_API_KEY="your_api_key_here"`

3. **Run the app**
   ```bash
   streamlit run main.py
   ```

## Deploy to Streamlit Community Cloud
1. Push this folder to a public GitHub repo.
2. On Streamlit, create a new app pointing to `main.py`.
3. In the app's **Secrets** panel, paste:
   ```toml
   GEMINI_API_KEY = "your_api_key_here"
   ```

## File Structure
```
compliance-chatbot/
├── main.py
├── requirements.txt
├── README.md
└── .streamlit/
    └── secrets.toml.example
```

## Notes
- If you do **not** set a GEMINI_API_KEY, the chatbot will still run and answer based on the local knowledge base (offline mode).
- You can extend `KNOWLEDGE_BASE` with your own topics or wire in a vector database later.
