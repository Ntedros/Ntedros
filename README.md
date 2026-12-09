# Hi, I'm Naod Tedros

**Talent Acquisition & HR Technology | Software Developer**<br>
Winnipeg, Manitoba

I work where people and technology meet. I'm a recruiter with over four years of full-cycle hiring experience, and I build the systems behind the work: HRIS and recruitment tools, data pipelines, dashboards and web apps for HR teams and small businesses.

- Latest: **Lumahire**, a hiring and HR app (ATS plus HRIS) with swipe review for hiring managers ([live demo](https://hiring-app-delta.vercel.app))
- Focus areas: HR technology, workforce optimization, workflow automation, data analytics, web development
- Open to: freelance projects, HR tech collaborations and recruiting conversations

---

## Featured projects

### Lumahire: hiring and HR app (ATS + HRIS)
A full hiring app, built the way Greenhouse and Lever work: jobs, a drag-and-drop pipeline, candidate profiles with notes and a timeline, interviews with scorecards, offers with approvals, reports and role-based access. Its signature feature is **swipe review**: hiring managers swipe right to invite to interview, left to pass, or up to flag for a second look, with the match score, skills and recruiter note on each card. One-click demo logins for recruiter, hiring manager and interviewer. The People side adds an HRIS with employee profiles, timesheets, time off and document signing.

![Swipe review in Lumahire](assets/boreal-hiring-swipe-review.jpg)

`Next.js 15` `TypeScript` `PostgreSQL` `Supabase` `Tailwind CSS` `Vercel` `Vitest` `GitHub Actions`
[Live demo](https://hiring-app-delta.vercel.app)

### HR Data Pipeline
Takes messy exports from an old ATS and HRIS (Excel and CSV), cleans and de-duplicates them, logs every problem, and loads a hiring database with metric views for time to fill, source quality and offer acceptance. On the sample data: 958 rows in, 931 loaded, 23 duplicates merged and 4 bad rows set aside for review. It also loads the Lumahire demo every night.

`Python` `pandas` `PostgreSQL` `SQL` `Docker` `pytest` `GitHub Actions`
[Repo](https://github.com/Ntedros/hr-data-pipeline)

### Canadian Organ Transplant Wait-List Analytics
ETL, SQL and machine learning on CIHI's national transplant data. Found that Manitoba had **3.5 people waiting for every transplant** in 2022, the highest in Canada and almost 3 times the national rate. k-means clustering puts Manitoba in a group of its own, and a backtested time-series model forecasts national transplants and donors to 2027 from 37 years of data.

`Python` `pandas` `scikit-learn` `statsmodels` `SQL` `ETL` `time-series forecasting`
[Repo](https://github.com/Ntedros/canada-transplant-waitlist-analytics)

### 24/7 Staff Scheduling Optimizer
Builds group home schedules with Google OR-Tools that follow Manitoba overtime and weekly rest rules, contracts and availability. On a sample home it cut labour cost 8.3% and overtime from 88 hours to zero against a coordinator-style schedule, and proves the result is optimal in under a second.

`Python` `Google OR-Tools` `Constraint programming` `Optimization` `Streamlit`
[Live app](https://naod-shift-scheduler.streamlit.app) · [Repo](https://github.com/Ntedros/shift-scheduling-optimizer)

### Manitoba Work Rules Assistant *(v1.0)*
Ask a plain-language question about Manitoba employment rules and get an answer that cites the official fact sheet. Search over 422 sections from 23 official fact sheets, with BM25 written from scratch. It finds the right source first 85% of the time and in the top 3 95% of the time, on a 40-question test set. A GitHub Actions job refreshes the fact sheets and re-runs the accuracy test every week.

`Python` `RAG` `BM25` `LLMs` `Streamlit` `GitHub Actions`
[Live app](https://mb-work-rules.streamlit.app) · [Repo](https://github.com/Ntedros/mb-work-rules-assistant)

### Himan's Kitchen website
Website for an Eritrean and Egyptian restaurant in downtown Winnipeg. Menu pages, catering and party tray info, contact forms, a photo gallery and Square online ordering for pickup.

`WordPress` `HTML` `CSS` `Square` `SEO`
[Repo](https://github.com/Ntedros/himans-kitchen-website) · [Live site](https://himanskitchen.com)

---

## Tech stack

**Web:** ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?logo=tailwindcss&logoColor=white) ![WordPress](https://img.shields.io/badge/WordPress-21759B?logo=wordpress&logoColor=white)

**Data and ML:** ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Power BI](https://img.shields.io/badge/Power_BI-F2C811?logo=powerbi&logoColor=black) ![Excel](https://img.shields.io/badge/Excel-217346?logo=microsoftexcel&logoColor=white)

**Automation:** ![Power Automate](https://img.shields.io/badge/Power_Automate-0066FF?logo=powerautomate&logoColor=white) ![SharePoint](https://img.shields.io/badge/SharePoint-0078D4?logo=microsoftsharepoint&logoColor=white) ![Google Workspace](https://img.shields.io/badge/Google_Workspace-4285F4?logo=google&logoColor=white)

**Tools:** ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)

**HR systems:** Payworks · GetHired ATS · Indeed · LinkedIn

---

## Connect

[LinkedIn](https://www.linkedin.com/in/naod-t-069818230)
