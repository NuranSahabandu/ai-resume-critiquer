# AI Resume Critique

An AI-powered resume analysis tool built with Streamlit and Google Gemini. Upload your resume and receive detailed, structured feedback tailored to a specific job role or general applications.

## Features

- Upload resumes in **PDF** or **TXT** format
- Optionally target feedback to a specific **job role**
- AI analysis covering:
  - Content clarity and impact
  - Skills presentation
  - Experience descriptions
  - Role-specific improvement recommendations
- Powered by **Google Gemini 2.5 Flash**

## Requirements

- Python 3.9+
- A [Google Gemini API key](https://aistudio.google.com/app/apikey)

## Setup

1. **Clone the repository**

   ```bash
   git clone <repo-url>
   cd resumeCritique
   ```

2. **Install dependencies**

   Using [uv](https://docs.astral.sh/uv/):

   ```bash
   uv sync
   ```

   Or with pip:

   ```bash
   pip install streamlit google-genai pypdf2 python-dotenv
   ```

3. **Configure your API key**

   Copy the example env file and add your key:

   ```bash
   cp .env.example .env
   ```

   Then edit `.env`:

   ```
   GOOGLE_API_KEY=your_google_api_key_here
   ```

## Usage

```bash
uv run streamlit run main.py
```

Open your browser to `http://localhost:8501`, upload your resume, optionally enter a target job role, and click **Analyze Resume**.

## Project Structure

```
resumeCritique/
├── main.py          # Streamlit app
├── pyproject.toml   # Project metadata and dependencies
├── .env.example     # Environment variable template
└── .gitignore
```
