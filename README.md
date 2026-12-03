# Backend Revision Platform

**Live site: https://devvish12.github.io/backend-revision-platform-/**

A professional, LeetCode-style revision platform for getting a **backend developer job by 31 Dec 2026**. Backend only — no frontend section, no AI section yet.

- **44 topics**, easy to advanced — JavaScript, TypeScript, Node.js, Express, Java, Spring Boot, SQL, MongoDB, Redis, auth & security, queues, WebSockets, microservices, testing, Docker, CI/CD, system design and interview prep.
- **14-day plan: 3 Dec – 16 Dec 2026.** Each day is 4–5 hours: Morning Theory (1 hr), Afternoon Coding (2 hrs), Evening Interview Questions (1 hr), Night Revision (1 hr).
- Every topic expands to: a detailed step-by-step guide, a simple explanation in easy words, a real-life example, a small code snippet, a Short Trick, a Build with this section (real large-product use + mini product feature), 2–3 interview questions, 1 practice task, and 20+ practice problems with real links — plus a checkbox.

## How to use

1. Open the live site (GitHub Pages link) or open `index.html` in any browser.
2. Start at **Day 1** and work in order. Do not skip ahead.
3. Click a topic to open it. Read the explanation, type the code yourself, answer the interview questions out loud, and finish the practice task.
4. Tick the checkbox only when the topic is truly done. Progress is saved in your browser (localStorage) and the progress bar updates.
5. Use the search box to jump to a topic (try `JWT`, `Redis`, `Docker`, `SQL`).
6. Finish a day only when all its topics are ticked, then move to the next day.

## Day plan

| Day | Date | Focus |
|-----|------|-------|
| 1 | 3 Dec 2026 | JS Foundation |
| 2 | 4 Dec 2026 | JS Advanced |
| 3 | 5 Dec 2026 | TypeScript |
| 4 | 6 Dec 2026 | Node.js Core |
| 5 | 7 Dec 2026 | Express & APIs |
| 6 | 8 Dec 2026 | Java Core |
| 7 | 9 Dec 2026 | Spring Boot |
| 8 | 10 Dec 2026 | Databases SQL |
| 9 | 11 Dec 2026 | NoSQL & Data Modelling |
| 10 | 12 Dec 2026 | Auth & Security |
| 11 | 13 Dec 2026 | Advanced Backend |
| 12 | 14 Dec 2026 | Testing & Performance |
| 13 | 15 Dec 2026 | DevOps & Deployment |
| 14 | 16 Dec 2026 | System Design & Interview |

## GitHub Pages deployment

This is a static site — one `index.html`, no build step, no npm, no backend.

1. Push `index.html` and `README.md` to the `main` branch, at the repository root.
2. In the repo go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**.
4. Save. GitHub gives you a link like `https://<username>.github.io/<repo>/` — that is the live website.

## Files

- `index.html` — the whole platform (inline CSS + vanilla JavaScript, works offline once loaded).
- `README.md` — this file.
- `build.py` — the generator script that builds `index.html` from the topic data (re-run it to regenerate after editing topics).
