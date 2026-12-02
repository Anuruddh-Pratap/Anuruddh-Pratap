<div align="center">

# Anuruddh Pratap

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://readme-typing-svg.demolab.com?font=Montserrat&weight=600&size=24&duration=3500&pause=1200&color=FFFFFF&center=true&vCenter=true&width=680&lines=Backend+Engineer;Python+%C2%B7+Django+%C2%B7+Django+REST+Framework;PostgreSQL+%C2%B7+REST+APIs+%C2%B7+JWT+Authentication;AI-Integrated+Applications+with+the+Claude+API" />
  <img src="https://readme-typing-svg.demolab.com?font=Montserrat&weight=600&size=24&duration=3500&pause=1200&color=24292F&center=true&vCenter=true&width=680&lines=Backend+Engineer;Python+%C2%B7+Django+%C2%B7+Django+REST+Framework;PostgreSQL+%C2%B7+REST+APIs+%C2%B7+JWT+Authentication;AI-Integrated+Applications+with+the+Claude+API" alt="Backend Engineer. Python, Django, Django REST Framework. PostgreSQL, REST APIs, JWT authentication. AI-integrated applications with the Claude API." />
</picture>

<p>
  <a href="https://github.com/Anuruddh-Pratap?tab=repositories"><img src="https://img.shields.io/badge/Repositories-24292F?style=for-the-badge&logo=github&logoColor=white" alt="Repositories" /></a>
  <a href="https://resume-ats-bot.vercel.app"><img src="https://img.shields.io/badge/ATS_Resume_Optimizer-Live-24292F?style=for-the-badge&logo=vercel&logoColor=white&labelColor=000000" alt="ATS Resume Optimizer, live" /></a>
  <a href="https://expense-tracker-omega-ten-64.vercel.app"><img src="https://img.shields.io/badge/Expense_Tracker-Live-24292F?style=for-the-badge&logo=vercel&logoColor=white&labelColor=000000" alt="Expense Tracker, live" /></a>
</p>

<img src="https://komarev.com/ghpvc/?username=Anuruddh-Pratap&label=Profile+views&color=24292f&style=flat-square" alt="Profile views" />

</div>

---

## Professional Summary

Backend engineer specializing in the design and delivery of web applications using **Python, Django and PostgreSQL**. Experienced in building REST APIs with token-based authentication, structuring business logic into maintainable service layers, and enforcing data ownership at the backend. Recent work focuses on integrating large language models into production systems, including tool-calling assistants that operate on a user's own data and multi-stage AI pipelines whose output is validated programmatically before use.

## Core Competencies

<details>
<summary><b>API Design and Development</b></summary>
<br/>

RESTful services with Django REST Framework; JWT authentication with token rotation and server-side revocation; OpenAPI / Swagger documentation; filtering, pagination and consistent error handling.

</details>

<details>
<summary><b>Data and Persistence</b></summary>
<br/>

Relational schema design on PostgreSQL; query-level access control so every query is scoped to its owner; precise monetary arithmetic with `Decimal`; migrations managed across local and serverless environments.

</details>

<details>
<summary><b>Applied AI Engineering</b></summary>
<br/>

Claude API integration through the Anthropic SDK; tool calling against application data; multi-agent orchestration; structured JSON output with programmatic validation and guided self-correction.

</details>

<details>
<summary><b>Software Quality and Deployment</b></summary>
<br/>

Automated testing with pytest and Django's test framework; layered architecture (views, services, selectors); serverless deployment on Vercel with managed PostgreSQL and environment-based secret management.

</details>

## Selected Projects

<table>
<tr>
<td width="50%" valign="top">

### [ATS Resume Optimizer](https://github.com/Anuruddh-Pratap/resume-ats-bot)

Tailors a candidate's resume to a specific job description. Three AI agents identify gaps, gather clarifying information from the candidate, and rewrite the content directly into the original Word template while preserving its formatting.

<a href="https://resume-ats-bot.vercel.app"><img src="https://img.shields.io/badge/Live_Application-000000?style=flat-square&logo=vercel&logoColor=white" alt="Live application" /></a>
<a href="https://github.com/Anuruddh-Pratap/resume-ats-bot"><img src="https://img.shields.io/badge/Source_Code-24292F?style=flat-square&logo=github&logoColor=white" alt="Source code" /></a>

<details>
<summary><b>Technical highlights</b></summary>
<br/>

- Three specialized agents (gap analysis, interviewing, rewriting), each with a single responsibility and structured JSON output
- Format-preserving editing at the paragraph level of the original `.docx`
- Programmatic validation of model output, with one guided self-correction before a request is rejected
- Accounts, a free usage allowance and paid credits through Razorpay, with idempotent webhook confirmation

**Stack:** Django 5 · PostgreSQL (Neon) · python-docx · Anthropic SDK · Razorpay · Vercel

</details>

<details>
<summary><b>Architecture</b></summary>
<br/>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
    A[Resume .docx + job description] --> B[Gap Analyst agent]
    B --> C[Interviewer agent]
    C --> D[Candidate answers]
    D --> E[Rewriter agent]
    E --> F{Output valid?}
    F -- Yes --> G[Written into original .docx]
    F -- No --> H[One guided correction]
    H --> I{Valid now?}
    I -- Yes --> G
    I -- No --> J[Rejected, credit refunded]
```

</details>

</td>
<td width="50%" valign="top">

### [Expense Tracker](https://github.com/Anuruddh-Pratap/expense-tracker)

A multi-user personal finance application covering income and expense tracking, categories, monthly budgets, dashboards, reporting and CSV/Excel export, with an AI assistant that answers natural-language questions about the user's finances.

<a href="https://expense-tracker-omega-ten-64.vercel.app"><img src="https://img.shields.io/badge/Live_Application-000000?style=flat-square&logo=vercel&logoColor=white" alt="Live application" /></a>
<a href="https://github.com/Anuruddh-Pratap/expense-tracker"><img src="https://img.shields.io/badge/Source_Code-24292F?style=flat-square&logo=github&logoColor=white" alt="Source code" /></a>

<details>
<summary><b>Technical highlights</b></summary>
<br/>

- REST API on Django REST Framework with JWT, rotating refresh tokens and server-side token revocation
- AI assistant using Claude tool calling, with every figure derived from queries scoped to the requesting user
- Business logic isolated in service and selector layers, with ownership enforced on every query
- Monetary values handled as `Decimal` throughout; interactive API documentation via Swagger/OpenAPI

**Stack:** Django 5.2 · Django REST Framework · PostgreSQL · Chart.js · Bootstrap 5 · pytest

</details>

<details>
<summary><b>Architecture</b></summary>
<br/>

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
    A[Browser] -- JWT --> B[DRF API views]
    B --> C[Serializers]
    C --> D[Services and selectors]
    D --> E[(PostgreSQL)]
    A -- question --> F[AI assistant]
    F -- tool calls --> D
```

</details>

</td>
</tr>
</table>

## Technical Skills

<table>
<tr>
<td><b>Languages</b></td>
<td>
  <a href="https://www.python.org" title="Python"><img src="https://skillicons.dev/icons?i=python&theme=dark" width="40" alt="Python" /></a>
  <a href="https://dev.java" title="Java"><img src="https://skillicons.dev/icons?i=java&theme=dark" width="40" alt="Java" /></a>
  <a href="https://developer.mozilla.org/docs/Web/JavaScript" title="JavaScript"><img src="https://skillicons.dev/icons?i=js&theme=dark" width="40" alt="JavaScript" /></a>
  <a href="https://dart.dev" title="Dart"><img src="https://skillicons.dev/icons?i=dart&theme=dark" width="40" alt="Dart" /></a>
</td>
</tr>
<tr>
<td><b>Backend</b></td>
<td>
  <a href="https://www.djangoproject.com" title="Django"><img src="https://skillicons.dev/icons?i=django&theme=dark" width="40" alt="Django" /></a>
  <a href="https://flask.palletsprojects.com" title="Flask"><img src="https://skillicons.dev/icons?i=flask&theme=dark" width="40" alt="Flask" /></a>
  <a href="https://www.postgresql.org" title="PostgreSQL"><img src="https://skillicons.dev/icons?i=postgres&theme=dark" width="40" alt="PostgreSQL" /></a>
</td>
</tr>
<tr>
<td><b>Frontend and Mobile</b></td>
<td>
  <a href="https://developer.mozilla.org/docs/Web/HTML" title="HTML"><img src="https://skillicons.dev/icons?i=html&theme=dark" width="40" alt="HTML" /></a>
  <a href="https://developer.mozilla.org/docs/Web/CSS" title="CSS"><img src="https://skillicons.dev/icons?i=css&theme=dark" width="40" alt="CSS" /></a>
  <a href="https://getbootstrap.com" title="Bootstrap"><img src="https://skillicons.dev/icons?i=bootstrap&theme=dark" width="40" alt="Bootstrap" /></a>
  <a href="https://flutter.dev" title="Flutter"><img src="https://skillicons.dev/icons?i=flutter&theme=dark" width="40" alt="Flutter" /></a>
</td>
</tr>
<tr>
<td><b>Tooling and Deployment</b></td>
<td>
  <a href="https://git-scm.com" title="Git"><img src="https://skillicons.dev/icons?i=git&theme=dark" width="40" alt="Git" /></a>
  <a href="https://github.com/Anuruddh-Pratap" title="GitHub"><img src="https://skillicons.dev/icons?i=github&theme=dark" width="40" alt="GitHub" /></a>
  <a href="https://vercel.com" title="Vercel"><img src="https://skillicons.dev/icons?i=vercel&theme=dark" width="40" alt="Vercel" /></a>
</td>
</tr>
<tr>
<td><b>AI / LLM</b></td>
<td>Claude API (Anthropic SDK) · tool calling · multi-agent pipelines</td>
</tr>
</table>

<details>
<summary><b>Currently learning</b></summary>
<br/>

<a href="https://fastapi.tiangolo.com" title="FastAPI"><img src="https://skillicons.dev/icons?i=fastapi&theme=dark" width="40" alt="FastAPI" /></a>
<a href="https://redis.io" title="Redis"><img src="https://skillicons.dev/icons?i=redis&theme=dark" width="40" alt="Redis" /></a>
<a href="https://www.rabbitmq.com" title="RabbitMQ"><img src="https://skillicons.dev/icons?i=rabbitmq&theme=dark" width="40" alt="RabbitMQ" /></a>
<a href="https://www.docker.com" title="Docker"><img src="https://skillicons.dev/icons?i=docker&theme=dark" width="40" alt="Docker" /></a>
<a href="https://kubernetes.io" title="Kubernetes"><img src="https://skillicons.dev/icons?i=kubernetes&theme=dark" width="40" alt="Kubernetes" /></a>
<a href="https://aws.amazon.com" title="AWS"><img src="https://skillicons.dev/icons?i=aws&theme=dark" width="40" alt="AWS" /></a>

Alongside distributed system design. Study notes: [backend-system-design-and-prep](https://github.com/Anuruddh-Pratap/backend-system-design-and-prep).

</details>

## GitHub Activity

<div align="center">

<img src="./profile-summary-card-output/graywhite/0-profile-details.svg" alt="Profile details and contribution history" width="100%" />

<img src="./profile-summary-card-output/graywhite/3-stats.svg" alt="GitHub statistics" width="49%" />
<img src="./profile-summary-card-output/graywhite/4-productive-time.svg" alt="Commits by time of day" width="49%" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=Anuruddh-Pratap&background=0D1117&border=30363D&stroke=30363D&ring=FFFFFF&fire=FFFFFF&currStreakNum=FFFFFF&sideNums=FFFFFF&currStreakLabel=FFFFFF&sideLabels=C9D1D9&dates=8B949E" />
  <img src="https://streak-stats.demolab.com?user=Anuruddh-Pratap&background=FFFFFF&border=D0D7DE&stroke=D0D7DE&ring=24292F&fire=24292F&currStreakNum=24292F&sideNums=24292F&currStreakLabel=24292F&sideLabels=57606A&dates=6E7781" alt="GitHub contribution streak" />
</picture>

<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Anuruddh-Pratap/Anuruddh-Pratap/output/snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/Anuruddh-Pratap/Anuruddh-Pratap/output/snake-light.svg" alt="Animated snake moving across the contribution graph" />
</picture>

<sub>Statistics and the contribution animation refresh automatically every day.</sub>

</div>

---

<div align="center">
<sub>Open to backend engineering opportunities. Please reach out through GitHub.</sub>
</div>
