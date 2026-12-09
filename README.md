# AI Career Copilot

A full-stack AI-powered resume analyzer and career roadmap generator built with Python, Flask, SQLAlchemy, TiDB Cloud, and the Groq LLM API.

**Live Demo:** [https://ai-career-copilot.onrender.com](https://ai-career-copilot.onrender.com)

## Key Features
- **Resume Parsing:** Extracts text from uploaded `.pdf` and `.docx` resumes using `PyPDF2` and `python-docx`.
- **AI Skill & Gap Analysis:** Evaluates resumes against target job roles via Groq (`openai/gpt-oss-120b`) to identify matched skills, missing skills, a step-by-step learning roadmap, and tailored interview questions.
- **User Authentication & History:** Supports account registration, session-based login, and persistent report history stored in a cloud database.

## Tech Stack
- **Backend:** Python, Flask, Gunicorn
- **Frontend:** HTML5, CSS3, Vanilla JavaScript, Jinja2
- **Database:** TiDB Cloud (Serverless MySQL) with SQLAlchemy ORM & PyMySQL
- **AI / LLM:** OpenAI Python SDK connected to Groq API

## Local Setup
1. Clone the repository:

       git clone https://github.com/Koushal-31/AI_CAREER_COPILOT.git

2. Create and activate a virtual environment, then install dependencies:

       python -m venv venv
       venv\Scripts\activate
       pip install -r requirements.txt

3. Create a `.env` file in the root directory:

       SECRET_KEY=your_secret_key
       GROQ_API_KEY=your_groq_api_key
       DATABASE_URL=your_tidb_connection_url

4. Run the application:

       python app.py