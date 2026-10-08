# Roadmap

Each release ends with a check that must pass before the next one starts. The full task list is in [PLAN.md](https://github.com/ThePlator/JobRadar/blob/main/PLAN.md).

| Release | What it adds | Exit check | Status |
|---|---|---|---|
| **v0.1 Ingest** | Telegram reader, link cleanup, duplicate merging, ad filtering, Notion rows, `stats` | 3 days of real channels with under 5% duplicate rows | ✅ built · 3-day check running |
| **v0.2 A: Reading** | Page fetching, Gemini extraction of company, role, location, skills, salary, deadline | | ✅ built |
| **v0.2 B: Matching** | Your filters, 0–100 match score with a reason, scam flags | Over 90% extraction accuracy on 100 labelled jobs | ⏳ next |
| **v0.2 C: Text-only posts** | Posts without links, poster images (OCR), Google Forms questions, merging reposts with different links | | planned |
| **v0.3 Resume** | Tailored one-page LaTeX resume from your profile, Drive link in Notion | One page and zero invented skills across 50 jobs | planned |
| **v0.4 Kit and email** | Pre-written form answers, cover letter, email alerts and digests, forward jobs by email, `doctor` | Shortlisted job to submitted form in under 5 minutes | planned |
| **v1.0 Launch** | Docker image, Notion template, docs, WhatsApp (experimental) | A new user running in under 15 minutes | planned |

Measured so far on real channels (3 days, 6 channels): 139 posts → 96 jobs, 12 ad links hidden, **0% likely duplicates**.
