#   📚 ****AI-Powered Smart Learning Assistant****
An educational web app built with Streamlit to help learners work with study materials and, over time, access AI-powered learning and career tools.

## What it does

The app currently includes a **PDF Study Assistant** that accepts a PDF, extracts readable text, and displays the extracted content for study.

## ``Features

- **PDF Study Assistant — available:** Upload a PDF and view its extracted text.
- **AI Chatbot — planned:** Ask academic questions.
- **Quiz Generator — planned:** Create quizzes from learning materials.
- **Career Guidance — planned:** Explore career recommendations.
flowchart LR
    User --> Streamlit["Streamlit App"]
    Streamlit --> PDF["PDF Study Assistant"]
    PDF --> Reader["pypdf PDF Reader"]
    Reader --> Text["Extracted Text"]
    Streamlit -. planned .-> AI["AI Chatbot"]
    Streamlit -. planned .-> Quiz["Quiz Generator"]
    Streamlit -. planned .-> Career["Career Guidance"]

> The chatbot, quiz generator, and career guidance sections are not implemented yet.

## Run the project

You’ll need Python and pip installed.

```bash
git clone https://github.com/yashwanthrao-gh/AI-Smart-Learning-System.git
cd AI-Smart-Learning-System

python -m venv .venv
```

Activate the virtual environment:

```bash
# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

Install dependencies and start the app:

```bash
pip install -r requirements.txt
streamlit run app.py
```

Streamlit will print a local URL to open in your browser.

## Project files

- `app.py` — Streamlit interface and module navigation
- `pdf_processor.py` — PDF text extraction
- `requirements.txt` — Python dependencies

## Current limitations

- The PDF assistant extracts text; it does not yet summarize or answer questions about the PDF.
- Scanned PDFs may not contain extractable text.
- AI features are planned and are not available yet.

## Roadmap

1. Improve PDF handling and study-material workflows.
2. Implement academic question-and-answer functionality.
3. Add quiz generation.
4. Develop career-guidance features.

timeline
    title Project Development
    Phase 1 : Project setup
            : Streamlit interface
            : PDF text extraction
    Phase 2 : AI chatbot
    Phase 3 : Quiz generation
    Phase 4 : Career guidance

## Contributing

Suggestions, bug reports, and contributions are welcome. Please describe the change or issue clearly and include steps to reproduce bugs when possible.
