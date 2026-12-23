# PipelineAI: Automated Resume Screening

An n8n workflow that screens and rates resumes with an LLM and stores the results in Supabase.

## Features

- **Automated screening** of resumes through an n8n workflow
- **LLM-based rating** using Llama 3.3 70B on Groq
- **Structured storage** of results in Supabase
- **Power BI reporting** connected to Supabase

## How it works

```mermaid
flowchart LR
    A[Resume input] --> B[Extract text]
    B --> C[Rate with Llama 3.3 70B]
    C --> D[Store in Supabase]
    D --> E[Power BI report]
```

## Tech stack

| Area | Tool |
|---|---|
| Orchestration | n8n |
| LLM | Groq (`llama-3.3-70b-versatile`) |
| Database | Supabase |
| Reporting | Power BI |

## Setup

1. Clone this repository: `git clone <repo-url>`
2. Import `<workflow-file>.json` into n8n.
3. Create a Supabase project and set up the tables: `<schema file>`.
4. Add your Groq and Supabase credentials in n8n.
5. Connect Power BI to the Supabase database.
6. Run the workflow with a sample resume to test it.

## Future enhancements

- Weighted scoring across criteria
- Improved retrieval (RAG v2)

## Author

**Praveen Balaji M**
MSc Computer Science, Kongunadu College of Arts and Science, Coimbatore
