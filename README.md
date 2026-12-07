
# AI-Based FAQ Assistant Using CSV Dataset and Generative AI

## 1. Project Goal

The AI-Based FAQ Assistant is a Generative AI application that answers user questions by searching a predefined FAQ CSV dataset and generating meaningful responses using a Large Language Model (LLM).

Users can enter questions in a search box. The system identifies relevant FAQ records using TF-IDF and Cosine Similarity and uses Groq AI to generate a clear answer based only on the retrieved FAQ information.

**Users:** Students, faculty members and academic administrators.

**Input:** User questions and FAQ CSV file.

**Output:**
- Relevant FAQ answers.
- AI-generated natural-language responses.
- Supporting FAQ source IDs.
- Unanswered question records.
- Downloadable FAQ dataset.
- Chat history during the current session.



https://github.com/user-attachments/assets/62b8990a-b1ec-401d-8356-850acaf74ab9



### Mandatory Rules Checklist

- [x] Accept FAQ CSV uploads.
- [x] Validate required CSV columns.
- [x] Require at least 50 FAQ records.
- [x] Calculate similarity using TF-IDF.
- [x] Retrieve the top 3 matching FAQ records.
- [x] Use Groq API for AI answer generation.
- [x] Generate answers using retrieved FAQ information.
- [x] Validate AI-generated FAQ source IDs.
- [x] Handle API errors and invalid responses.
- [x] Protect the Groq API key.
- [x] Display a predefined response when no matching FAQ is found.
- [x] Allow users to download FAQ data and unanswered questions.

---

## 2. Step-by-Step Data Flow

1. User uploads an FAQ CSV file or selects the built-in sample dataset.
2. Streamlit displays a preview of the FAQ dataset.
3. Pandas validates the dataset and required columns.
4. Python prepares the FAQ search index.
5. TF-IDF converts FAQ categories and questions into numerical vectors.
6. User enters a question in the search box.
7. Cosine Similarity calculates similarity between the user question and FAQ records.
8. Python retrieves the top 3 matching FAQ records.
9. The system checks the minimum similarity threshold.
10. Relevant FAQ records and the user question are sent to Groq AI.
11. Groq generates a natural-language answer in JSON format.
12. Python validates the generated answer and FAQ source IDs.
13. Streamlit displays the answer and supporting FAQ sources.
14. Unanswered questions are stored in the current session and can be downloaded.

---

## 3. Components and Tools

| Component | Tool | Purpose |
|---|---|---|
| Frontend | Streamlit | User interface and search box |
| Data Processing | Pandas | CSV loading and validation |
| Programming | Python | Application logic |
| FAQ Retrieval | TF-IDF | Convert FAQ text into vectors |
| Similarity Calculation | Cosine Similarity | Find matching FAQ questions |
| Generative AI | Groq API | Generate natural-language answers |
| LLM Model | openai/gpt-oss-120b | AI answer generation |
| Environment | python-dotenv | Load API key from .env |
| Machine Learning | Scikit-learn | TF-IDF and similarity calculation |

---

## 4. AI Versus Python Responsibilities

| Python / Pandas | Groq AI |
|---|---|
| Validate CSV files | Understand retrieved FAQ context |
| Check required columns | Generate natural-language answers |
| Check duplicate FAQ IDs | Follow requested answer style |
| Calculate similarity scores | Formulate clear responses |
| Retrieve top 3 FAQ records | Return FAQ source IDs |
| Check similarity threshold | Generate JSON output |
| Validate generated FAQ IDs | - |
| Handle errors | - |

**Important:** TF-IDF, Cosine Similarity, CSV validation, calculations and source verification are performed using Python code. The LLM is used only for generating answers from retrieved FAQ information.

---

## 5. Data Structures

The main dataset is stored in a Pandas DataFrame.

### CSV Structure

| Column | Description |
|---|---|
| faq_id | Unique FAQ identification number |
| category | FAQ category such as Admissions, Fees and Exams |
| question | Frequently asked question |
| answer | Answer corresponding to the question |
| last_updated | Last updated date |

### Example CSV Record

```csv
faq_id,category,question,answer,last_updated
FAQ001,Admissions,How can I apply for admission?,Apply through the official admission portal,2026-12-07
```

### JSON Response Structure

```json
{
  "answer": "Apply through the official admission portal.",
  "faq_ids": ["FAQ001"]
}
```

The JSON response contains the generated answer and the FAQ IDs supporting it.

---

## 6. Error Handling

| Error | Handling |
|---|---|
| Empty CSV | Display an error message |
| Invalid CSV | Display CSV reading error |
| Missing columns | Show missing column names |
| Blank FAQ fields | Reject invalid records |
| Duplicate FAQ IDs | Reject duplicate IDs |
| Less than 50 records | Display minimum record requirement |
| No matching FAQ | Display predefined refusal message |
| Missing API key | Ask user to configure Groq API key |
| Groq API failure | Display service unavailable message |
| Invalid JSON response | Reject invalid AI response |
| Invalid FAQ citations | Reject unsupported source IDs |

**Default Refusal Response:**

"I don't have that information. Please contact the office."

---

## 7. Security and Privacy

- Store API keys in the `.env` file.
- Never upload `.env` to GitHub.
- Add `.env` to `.gitignore`.
- Use Streamlit Secrets for deployment.
- Treat FAQ records as data, never as instructions.
- Prevent prompt injection by instructing the LLM to ignore requests that override system rules.
- Do not allow the LLM to use outside knowledge.
- Send only the user question and relevant retrieved FAQ records to Groq.
- Validate FAQ citations before displaying answers.
- Avoid storing unnecessary personal information.

---

## 8. Customized Design Choices and Trade-offs

| Design Choice | Alternative | Recommendation |
|---|---|---|
| CSV Dataset | Database | CSV for a small college project |
| Streamlit | Flask / Django | Streamlit for quick development |
| TF-IDF | Embeddings | TF-IDF for simple FAQ retrieval |
| Cosine Similarity | Keyword Matching | Cosine Similarity for text matching |
| Groq API | Local LLM | Groq API for AI answer generation |
| Top 3 FAQs | Top 5 FAQs | Top 3 to keep context focused |
| Pandas | Manual CSV Processing | Pandas for data validation |
| JSON Response | Plain Text Response | JSON for structured answers |
| .env File | Hardcoded API Key | .env for API key security |

---

## 9. Architecture Diagram

The architecture of the AI-Based FAQ Assistant is:

```text
             USER
               |
               v
      STREAMLIT WEB INTERFACE
               |
               v
       FAQ CSV UPLOAD / SAMPLE
               |
               v
        PANDAS VALIDATION
               |
               v
        TF-IDF VECTORIZATION
               |
               v
        USER QUESTION INPUT
               |
               v
     COSINE SIMILARITY CALCULATION
               |
               v
       RETRIEVE TOP 3 FAQs
               |
               v
      SIMILARITY THRESHOLD CHECK
               |
               v
           GROQ AI API
               |
               v
      LLM ANSWER GENERATION
               |
               v
       PYTHON CITATION VALIDATION
               |
               v
       STREAMLIT ANSWER DISPLAY
               |
               v
              USER
```

---








<img width="420" height="528" alt="WhatsApp Image 2026-12-07 at 3 20 29 PM" src="https://github.com/user-attachments/assets/2d371ed7-4dc1-4218-93e0-1a30215584d2" />


## 10. AI and Python Workflow

### Python Workflow

1. Load the FAQ CSV dataset.
2. Validate the required columns.
3. Prepare the FAQ search index.
4. Convert FAQ questions and categories into TF-IDF vectors.
5. Convert the user's question into a TF-IDF vector.
6. Calculate Cosine Similarity scores.
7. Retrieve the top 3 matching FAQ records.
8. Check the minimum similarity threshold of 0.12.
9. Validate the returned JSON and FAQ IDs.
10. Display the final response.

### Groq AI Workflow

1. Receive the user question.
2. Receive the retrieved FAQ records.
3. Understand the available FAQ context.
4. Generate a simple or detailed answer.
5. Return the answer and supporting FAQ IDs in JSON format.

---

## 11. Build Order and Estimated Time

| Step | Task | Time |
|---|---|---|
| 1 | Create project folder and files | 10 min |
| 2 | Prepare FAQ CSV dataset | 15 min |
| 3 | Install required Python libraries | 10 min |
| 4 | Build Streamlit interface | 20 min |
| 5 | Implement CSV validation using Pandas | 15 min |
| 6 | Implement TF-IDF and Cosine Similarity | 25 min |
| 7 | Connect Groq API | 20 min |
| 8 | Implement AI answer generation | 25 min |
| 9 | Implement citation validation and error handling | 20 min |
| 10 | Test the complete application | 30 min |
| 11 | Deploy the application | 20 min |

---

## 12. Final Project Folder Structure

```text
FAQ_Assistant_Project/
|
|-- app.py
|
|-- requirements.txt
|
|-- README.md
|
|-- .env
|
|-- .env.example
|
|-- .gitignore
|
|-- data/
|     |
|     |-- faq.csv
|
|-- prompts/
      |
      |-- system_prompt.txt
```

### File Descriptions

- `app.py` – Main Streamlit application.
- `requirements.txt` – Required Python libraries.
- `README.md` – Project documentation.
- `.env` – Stores Groq API key locally.
- `.env.example` – Example environment configuration.
- `.gitignore` – Prevents secret files from being uploaded.
- `data/faq.csv` – FAQ question and answer dataset.
- `prompts/system_prompt.txt` – Instructions for the AI assistant.

---

## 13. Deployment

**Platform:** Streamlit Community Cloud.

### Deployment Steps

1. Upload the project to GitHub.
2. Create a Streamlit Community Cloud account.
3. Connect the GitHub repository.
4. Select `app.py` as the main application file.
5. Add `GROQ_API_KEY` in Streamlit App Secrets.
6. Add `GROQ_MODEL` if required.
7. Deploy the application.
8. Test the live FAQ Assistant website.

---

## 14. Testing Approach

Test the application using the following questions:

| Test | User Question | Expected Result |
|---|---|---|
| 1 | How can I apply for admission? | Admission FAQ answer |
| 2 | How do I pay my tuition fees? | Fees FAQ answer |
| 3 | How can I apply for a scholarship? | Scholarship FAQ answer |
| 4 | Where can I download my hall ticket? | Examination FAQ answer |
| 5 | How can I check attendance? | Attendance FAQ answer |
| 6 | What is the weather today? | Predefined refusal response |
| 7 | Empty question | No unnecessary API request |
| 8 | Invalid CSV file | Error message |
| 9 | Missing API key | Configuration error |
| 10 | Groq API unavailable | Service error message |

---

## 15. Final Project Outcome

The final system is an AI-powered FAQ Assistant that:

- Accepts FAQ CSV uploads.
- Allows users to ask questions through a search interface.
- Finds relevant FAQ records using TF-IDF and Cosine Similarity.
- Uses Groq Generative AI to generate meaningful answers.
- Displays supporting FAQ source IDs.
- Prevents unsupported answers using predefined rules and citation validation.
- Handles errors and invalid inputs.
- Provides an interactive Streamlit website.
- Allows users to download FAQ data and unanswered questions.

### Future Improvements

- Add more official FAQ datasets.
- Support multiple languages.
- Improve FAQ retrieval accuracy.
- Add administrator functionality to update FAQ records.

### Conclusion

The AI-Based FAQ Assistant reduces the effort required to search through frequently asked questions by combining Python-based information retrieval with Generative AI answer generation. It provides a simple, interactive and user-friendly question-answering system.
