# AI Resume Screener

An AI-powered resume screening system that evaluates candidate resumes against a job description using Groq LLM and Pydantic.

## Features

- Automated resume screening
- Job description-based evaluation
- Structured output using Pydantic
- Multiple sample resumes

## Tech Stack

- Python
- Groq API
- Pydantic
- Python-dotenv
- uv

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/Adityairl/ai-resume-screener.git
cd ai-resume-screener
```

### 2. Install dependencies

```bash
uv sync
```

### 3. Configure environment variables

Create a `.env` file and add your API key.

```env
GROQ_API_KEY=your_api_key_here
```

### 4. Run the application

```bash
uv run run.py
```

## Project Structure

- `run.py` — Main application
- `resumes/` — Sample resumes
- `src/` — Source code
- `pyproject.toml` — Project dependencies

## Future Improvements

- Streamlit dashboard
- PDF resume parsing
- Candidate ranking system
- Semantic similarity using embeddings

## Author

Aditya Jaiswal

[GitHub](https://github.com/Adityairl)