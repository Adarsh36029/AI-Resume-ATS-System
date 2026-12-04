# AI Resume ATS System

**Developed by:** Adarsh Singh

An AI-powered Applicant Tracking System (ATS) and resume analyzer that evaluates how well a resume matches a job description, calculates category-wise ATS scores, and provides actionable LLM-generated improvement suggestions.
## Demo


https://github.com/user-attachments/assets/9c85fdfb-3d70-47d8-97cf-6ea923987d59


## Key Features
- **Resume Parsing & Skill Extraction:** Supports PDF, DOC, and DOCX resumes to extract skills, experience, and formatting details.
- **Semantic JD Matching:** Uses NLP embeddings to compare resume content against target job descriptions for semantic similarity.
- **ATS Scoring & AI Feedback:** Generates an overall ATS score, category breakdown (formatting, keywords, content, skill validation), and tailored suggestions via Groq LLM.
- **User Accounts & PDF Export:** Saves past resume analyses in Supabase with authentication and exports detailed feedback reports as PDFs.

## Tech Stack
- **Frontend:** Streamlit
- **Backend:** FastAPI (Python)
- **NLP & AI:** spaCy (`en_core_web_md`), Sentence Transformers (`all-MiniLM-L6-v2`), Groq API (Llama 3)
- **Auth & Database:** Supabase
- **PDF Report Generation:** WeasyPrint, Jinja2

## Project Structure
- `backend/` - FastAPI application, NLP scoring services, and API routes
- `frontend/` - Streamlit user interface, views, and components
- `jupyter notebooks/` - Experimentation and dataset preparation notebooks
- `requirements.txt` - Backend and frontend Python dependencies
