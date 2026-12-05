---
layout: project
title: Academia
description: Find professors by research interest and get their papers summarized.
tech: Node.js · React · MongoDB · Typesense · AWS Lambda · SQS · Textract
img: assets/img/academia.jpg
importance: 1
category: software
featured: 3
github_repos:
  - label: Frontend
    url: https://github.com/RithvikR1218/Academia-frontend
  - label: Backend
    url: https://github.com/RithvikR1218/Academia-backend
demo: https://academia-frontend-kappa.vercel.app
related_publications: false
---

- **Search:** Typesense gives fuzzy, synonym-aware search over research interests, about 10× faster than before.
- **Summaries:** an event-driven AWS pipeline (API Gateway → Lambda → SQS → Textract → BART) summarizes papers on demand, without duplicate work.
- **Responsive:** the frontend polls a status field instead of waiting on long model runs.
