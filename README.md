# Job Description Analyser – Potential Quest

AI-powered job description analyser for HR managers and recruiters.
Built by Potential Quest — international IT recruitment specialists.

## What It Does

Paste any job description and get instant:

- **Quality Score** — honest rating of your JD out of 100
- **Must-Have vs Nice-to-Have** — AI splits your requirements automatically
- **Market Difficulty** — how hard is this role to fill in Germany/Europe
- **Top 3 Improvements** — specific actionable suggestions
- **Potential Quest CTA** — tailored next step based on difficulty

## Languages

Fully available in English and German.

## How To Use

1. Open the tool
2. Select language — EN or DE
3. Paste your job description
4. Accept GDPR checkbox
5. Click Analyse Now
6. View your score
7. Click See Full Analysis for full breakdown

## Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** FastAPI (Python) on Render.com
- **AI Model:** Llama 3.3 70B via Groq API
- **Hosting:** GitHub Pages

## Architecture

    User Browser (GitHub Pages)
          ↓
    index.html — no API keys, no secrets
          ↓
    FastAPI Backend (Render.com) — private repo
          ↓
    Groq API — Llama 3.3 70B

No API keys are stored in this repository.
All AI calls are proxied through a secure backend.

## Security

- Zero API keys in frontend code
- Backend is private repository
- Groq API key stored as environment variable on Render
- GDPR compliant — no data stored, AI processing disclosed

## Related Repositories

- Backend: private repo `pq-backend` — FastAPI + Groq

## Live Tool

[potentialquest.github.io/job-description-analyser](https://potentialquest.github.io/job-description-analyser)

## Contact

**Potential Quest**
- Website: [potentialquest.de](https://potentialquest.de)
- Email: info@potentialquest.de

---
*Built by Potential Quest — AI-powered international IT recruitment*
