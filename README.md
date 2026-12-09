# AI Resume Analyzer Pro

A Streamlit app for comparing a résumé with a job description. It extracts text from both PDFs, asks Groq for a structured comparison, and packages the results in a downloadable PDF.

[Streamlit deployment](https://ai-resume-analyzer-cxkotgmr5d2ujg59erkt2i.streamlit.app/)

## Run locally

From the repository root, create and activate a virtual environment. On macOS or Linux, use `source .venv/bin/activate`.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Try it

Enter your Groq API key in the sidebar, upload text-based PDFs for the résumé and job description, and click **Analyze Resume**. Review the scored categories, matching and missing skills, suggested edits, and interview questions. Download the report for a copy.

## Repository layout

```text
app.py                 Streamlit interface and report download
utils/pdf_reader.py    PyPDF extraction
utils/ai_analyzer.py   Groq prompt and JSON response parsing
utils/pdf_report.py    ReportLab output
requirements.txt       Runtime dependencies
```

## Scope and limitations

The match score is an LLM estimate for applicant self-review. It has no validated relationship to a specific employer’s screening system. Input text is sent to Groq. Use synthetic documents for a demo. Set `GROQ_MODEL` to override the default `openai/gpt-oss-120b`.

Built by [Ayush Sankhyan](https://github.com/ayushsankhyan).
