# Applied AI Automation & Analytics

**Status:** In progress (started December 2026)
**Author:** Bijo Joseph · [iambijo.ca](https://iambijo.ca)

A self-directed, hands-on program where I build AI-powered workflow automations and data dashboards, one working project each week. Every step is documented here with the files I built and screenshots of the results.

## Why I am doing this

Small businesses want to use AI, but most do not have the time or skills to set it up. This project teaches me to:

- **Automate** everyday business tasks with workflows and AI (weeks 1–3)
- **Analyze** the results with SQL and dashboards, so the value can be measured (weeks 4–5)
- **Document** everything clearly, the way an IT team would expect (week 6)

## Tools

| Tool | What I use it for |
|---|---|
| Docker | Runs n8n in an isolated container on my computer, so the same setup can later move to a cloud server |
| n8n | Builds the workflows: forms, emails, database updates and AI steps |
| Supabase (PostgreSQL) | Stores the data: leads, reports and results |
| AI APIs | Write summaries and reports inside the workflows |
| SQL | Analyzes the stored data |
| Looker Studio | Shows the results as a live dashboard |

## Progress

- [ ] **Week 1:** n8n basics with Docker. A form that sends a welcome email and adds a row to Google Sheets
- [ ] **Week 2:** Supabase basics. A leads database with security rules
- [ ] **Week 3:** n8n + Supabase + AI. An AI Readiness Score pipeline that writes a report, waits for my approval and emails it *(Milestone 1)*
- [ ] **Week 4:** SQL analysis of the leads data
- [ ] **Week 5:** An AI ROI dashboard in Looker Studio *(Milestone 2)*
- [ ] **Week 6:** Case study and final write-up

## Repository layout

```
docker/          Docker setup for n8n (docker-compose.yml, .env.example)
workflows/       n8n workflows exported as JSON, one per week
database/        Supabase tables and security rules (SQL)
analysis/        SQL analysis queries
dashboard/       Dashboard screenshots and link
docs/
  ci-results/    Screenshots of results on Mac, Windows and Linux
  weekly-notes/  What I learned each week
```

## How to run

Step-by-step instructions for Mac, Windows and Linux are added in week 1, when the Docker setup is built.

## Test results

Screenshots of each week's results are added to `docs/ci-results/` as each week is completed.

## Security

Passwords, API keys and the `.env` file are never committed. The `.gitignore` file keeps them out of the repository, and `.env.example` lists the setting names only. No real client data is stored here; all examples use sample data that I create and label as such.
