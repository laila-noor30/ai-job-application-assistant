# AI Job Application Assistant

An n8n workflow that generates a tailored cover letter and resume summary
from a job post and a resume, then emails the result as a PDF.

## How it works
1. User submits email, job post and resume (PDF) through an n8n form
2. Google Sheets checks the user's usage
3. Resume text is extracted from the PDF
4. A Gemini AI Agent writes the cover letter and resume summary
5. The result is converted to PDF (PDFShift)
6. The PDF is emailed to the user via Gmail
7. Usage is logged in Google Sheets

## Tools
n8n, Google Gemini, PDFShift, Gmail, Google Sheets

## Setup
1. Import `workflow/ai-job-application-assistant.json` into n8n
2. Add your own credentials (Gemini, PDFShift, Gmail, Google Sheets)
3. Replace the Google Sheet ID with your own
4. Test using the files in `sample-data/`

## Screenshot
![Workflow](screenshots/workflow.png)