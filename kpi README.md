# Autonomous KPI Watchdog with Root-Cause Analysis

An n8n workflow that checks business KPIs for anomalies, uses an LLM to explain the likely cause, verifies that explanation and emails an alert.

## Features

- **Anomaly detection** on KPI data, with separate paths for anomaly and normal runs
- **Root-cause analysis** with Google Gemini, combined with a data-quality check in one structured prompt
- **Hypothesis verification** before the result is reported
- **Email alerts** via Gmail, styled as a dashboard (key metrics, trends, category table, root cause, verification checks, data quality)
- **Anomaly logging** to a database table as an audit trail
- **Power BI dashboard** for deeper analysis (in progress)

## How it works

```mermaid
flowchart TD
    A[Anomaly check] --> B{Anomaly?}
    B -- Yes --> C[Prepare evidence]
    C --> D[Gemini: data quality + root cause]
    D --> E[Verify hypotheses]
    E --> F[Build alert email]
    F --> G[Send via Gmail]
    E --> H[Log anomaly to database]
    B -- No --> I[LLM summary]
    I --> J[Build HTML report]
    J --> K[Send via Gmail]
    B -- No --> L[Flatten record and save row]
```

## Tech stack

| Area | Tool |
|---|---|
| Orchestration | n8n |
| LLM | Google Gemini |
| Alerts | Gmail |
| Dashboard | Power BI |
| Storage | Database table (`<your database>`) |

## Setup

1. Clone this repository: `git clone <repo-url>`
2. Import `<workflow-file>.json` into n8n.
3. Add credentials for Gemini, Gmail and your database.
4. Point the data source to your KPI data: `<data source>`.
5. Set the alert recipient in the Gmail node.
6. Run the workflow manually to test it, then activate it.

## Testing

The anomaly branch and alert email were tested with a forced anomaly.

## Future improvements

- Complete the Power BI dashboard
- `<other planned work>`

## Author

**Praveen Balaji M**
MSc Computer Science, Kongunadu College of Arts and Science, Coimbatore
