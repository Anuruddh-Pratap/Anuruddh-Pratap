<div align="center">

# Anuruddh Pratap

**Backend Engineer** · Python · Django · PostgreSQL · Applied AI

<img src="https://readme-typing-svg.demolab.com?font=Inter&weight=500&size=20&duration=3500&pause=1200&color=2F81F7&center=true&vCenter=true&width=620&lines=Backend+Engineer;Python+%C2%B7+Django+%C2%B7+Django+REST+Framework;PostgreSQL+%C2%B7+REST+APIs+%C2%B7+JWT+Authentication;AI-Integrated+Applications+with+the+Claude+API" alt="Backend Engineer. Python, Django, Django REST Framework. PostgreSQL, REST APIs, JWT authentication. AI-integrated applications with the Claude API." />

<a href="https://github.com/Anuruddh-Pratap?tab=repositories"><img src="https://img.shields.io/badge/Repositories-181717?style=flat-square&logo=github&logoColor=white" alt="Repositories" /></a>
<a href="https://resume-ats-bot.vercel.app"><img src="https://img.shields.io/badge/ATS_Resume_Optimizer-Live-2F81F7?style=flat-square&logo=vercel&logoColor=white" alt="ATS Resume Optimizer, live" /></a>
<a href="https://expense-tracker-omega-ten-64.vercel.app"><img src="https://img.shields.io/badge/Expense_Tracker-Live-2F81F7?style=flat-square&logo=vercel&logoColor=white" alt="Expense Tracker, live" /></a>

</div>

---

## Professional Summary

Backend engineer specializing in the design and delivery of web applications using **Python, Django and PostgreSQL**. Experienced in building REST APIs with token-based authentication, structuring business logic into maintainable service layers, and enforcing data ownership at the backend. Recent work focuses on integrating large language models into production systems, including tool-calling assistants that operate on a user's own data and multi-stage AI pipelines whose output is validated programmatically before use. Both projects below are deployed and publicly accessible.

## Core Competencies

- **API design and development:** RESTful services with Django REST Framework, JWT authentication with token rotation and revocation, OpenAPI documentation
- **Data and persistence:** relational schema design, PostgreSQL, query-level access control, precise monetary arithmetic with `Decimal`
- **Applied AI engineering:** Claude API integration, tool calling, multi-agent orchestration, structured output validation
- **Software quality:** automated testing with pytest and Django's test framework, layered architecture, production-ready configuration
- **Deployment:** serverless deployment on Vercel with managed PostgreSQL (Neon), environment-based secret management

## Selected Projects

<table>
<tr>
<td width="50%" valign="top">

### [ATS Resume Optimizer](https://github.com/Anuruddh-Pratap/resume-ats-bot)

A web application that tailors a candidate's resume to a specific job description. A pipeline of three AI agents identifies gaps, gathers clarifying information from the candidate, and rewrites the content directly into the candidate's original Word template while preserving its formatting.

[Live application](https://resume-ats-bot.vercel.app) · [Source code](https://github.com/Anuruddh-Pratap/resume-ats-bot)

<details>
<summary><b>Technical highlights</b></summary>
<br/>

- Orchestrated three specialized agents (gap analysis, interviewing, rewriting), each with a single responsibility and structured JSON output
- Format-preserving document editing at the paragraph level of the original `.docx` file
- Programmatic validation of model output, with one guided self-correction attempt before a request is rejected
- User accounts, a free usage allowance and paid credits through Razorpay, with idempotent payment confirmation via webhook

**Stack:** Django 5, PostgreSQL (Neon), python-docx, Anthropic SDK, Razorpay, Vercel

</details>

</td>
<td width="50%" valign="top">

### [Expense Tracker](https://github.com/Anuruddh-Pratap/expense-tracker)

A multi-user personal finance application covering income and expense tracking, categories, monthly budgets, dashboards, reporting and CSV/Excel export, with an AI assistant that answers natural-language questions about the user's finances.

[Live application](https://expense-tracker-omega-ten-64.vercel.app) · [Source code](https://github.com/Anuruddh-Pratap/expense-tracker)

<details>
<summary><b>Technical highlights</b></summary>
<br/>

- REST API built on Django REST Framework with JWT authentication, rotating refresh tokens and server-side token revocation
- AI assistant using Claude tool calling, with every figure derived from database queries scoped to the requesting user
- Business logic isolated in service and selector layers, with ownership enforced on every query
- Monetary values handled as `Decimal` throughout; interactive API documentation via Swagger/OpenAPI

**Stack:** Django 5.2, Django REST Framework, PostgreSQL, Chart.js, Bootstrap 5, pytest

</details>

</td>
</tr>
</table>

## Technical Skills

| Area | Technologies |
|---|---|
| **Languages** | Python, Java, JavaScript, Dart, SQL |
| **Backend** | Django, Django REST Framework, Flask, SimpleJWT |
| **Databases** | PostgreSQL, SQLite |
| **AI / LLM** | Claude API (Anthropic SDK), tool calling, multi-agent pipelines |
| **Frontend and Mobile** | HTML, CSS, Bootstrap, Chart.js, Flutter |
| **Testing and Tooling** | pytest, Git, GitHub, OpenAPI / Swagger |
| **Cloud and Deployment** | Vercel, Neon (serverless PostgreSQL) |

## Professional Development

Currently deepening expertise in **FastAPI, Redis, RabbitMQ, Docker, Kubernetes, AWS and distributed system design**. Study notes are maintained in [backend-system-design-and-prep](https://github.com/Anuruddh-Pratap/backend-system-design-and-prep).

---

<div align="center">
<sub>Open to backend engineering opportunities. Please reach out through GitHub.</sub>
</div>
