# FAQ Assistant from a Fixed Knowledge Base

## Included
- `app.py` — Streamlit chatbot application
- `data/faq.csv` — 50 synthetic sample FAQs
- `prompts/system_prompt.txt` — grounded-answer prompt reference
- `requirements.txt` — Python dependencies
- `.env.example` — API key configuration example

## Requirements
Install Python 3.10 or newer.

## Run on Windows
1. Extract this ZIP.
2. Open the extracted `FAQ_Assistant_Project` folder in VS Code.
3. Open Terminal in that folder.
4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

5. Create a file named `.env` in the project folder by copying `.env.example`.
6. Replace the placeholder with your own Groq API key:

   ```env
   GROQ_API_KEY=your_actual_api_key
   ```

7. Start the app:

   ```bash
   streamlit run app.py
   ```

8. Open the local URL shown in the terminal (normally http://localhost:8501).

Get a Groq API key from https://console.groq.com/.

## Dataset
The included 50 FAQs are synthetic examples. Replace them with verified official college/company FAQs before real-world use or submission. The app also allows you to upload a different CSV with these exact columns:
`faq_id`, `category`, `question`, `answer`, `last_updated`.

## Important
- Never share your API key or commit `.env` to GitHub.
- `.env.example` contains only a placeholder.
- Test the refusal behavior, citations, prompt-injection handling, invalid CSV handling, and API error handling before submission.
- The retrieval threshold may need tuning against your actual FAQ dataset.
