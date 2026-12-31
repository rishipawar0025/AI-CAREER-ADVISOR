# SkillRadar AI 🚀

An AI-powered career gap auditor and upskilling roadmap generator built with **FastAPI**, **LangGraph**, and **Groq LLM** (`openai/gpt-oss-120b`). Upload a resume (PDF/DOCX/TXT) or enter details manually to get a candid reality-check, **Skill Deprecate Runway (SDR)**, **PECC** automation protection score, **UPE** adaptability score, and a 90-day execution blueprint.

## 🌐 Live Demo
- **Frontend (Vercel):** `<apna-vercel-live-link-yahan-daalo>`
- **Backend API (Render):** `https://ai-career-advisor-1-uh88.onrender.com`
- **API Docs (Swagger UI):** `https://ai-career-advisor-1-uh88.onrender.com/docs`

## 🛠️ Tech Stack
- **Backend:** FastAPI, Python, Pydantic, Uvicorn
- **AI / LLM Pipeline:** LangChain, LangGraph, Groq (`openai/gpt-oss-120b`)
- **Document Parsing:** `pypdf`, `docx2txt`
- **Deployment:** Vercel (Frontend) & Render (Backend)

## ✨ Key Features
- **Strict Priority Parsing:** Uploaded resume files automatically override manual form inputs.
- **Structured JSON Audit:** Uses `JsonOutputParser` with Pydantic schemas to compute runway days, PECC, and UPE scores.
- **Reality-Check Evaluation:** Flags domain mismatches honestly instead of giving generic validation.
- **90-Day Blueprint:** Generates a phased technical upskilling roadmap in Markdown.

## ⚙️ Environment Variables
Configure the following in your `.env` or Render dashboard:
```env
GROQ_API_KEY=your_groq_api_key_here
```

git clone https://github.com/rishipawar0025/AI-CAREER-ADVISOR.git
cd ai-career-advisor
pip install -r requirements.txt
uvicorn main:app --reload
