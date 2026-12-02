<div align="center">

<a href="https://github.com/Anuruddh-Pratap">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3000&pause=1000&color=2F81F7&center=true&vCenter=true&width=640&lines=Hi+%F0%9F%91%8B+I'm+Anuruddh;Backend+Engineer;Python+%C2%B7+Django+%C2%B7+PostgreSQL;Building+AI-powered+apps+with+Claude" alt="Typing banner: Backend Engineer, Python, Django, PostgreSQL, building AI-powered apps with Claude" />
</a>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django" />
  <img src="https://img.shields.io/badge/DRF-A30000?style=for-the-badge&logo=django&logoColor=white" alt="Django REST Framework" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude API" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
</p>

</div>

## About me

I'm a backend engineer who builds web applications in **Python and Django** on **PostgreSQL**, and puts them in production. Lately I've been building apps where **Claude** does real work: agents that call tools against a user's own data, and multi-step pipelines whose output is checked by code before it's used.

- 🔭 Building: AI-assisted apps with Django and the Claude API
- 🌱 Learning: FastAPI, Redis, RabbitMQ, Docker, Kubernetes, AWS and system design ([prep notes](https://github.com/Anuruddh-Pratap/backend-system-design-and-prep))
- ⚡ Focus: clean service layers, backend-enforced data ownership, and apps that actually ship

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 📄 [ATS Resume Optimizer](https://github.com/Anuruddh-Pratap/resume-ats-bot)

Upload a resume (.docx) and a job description. Three Claude agents find the gaps, ask you about them, and rewrite the resume **into your original Word template**, keeping its formatting.

<a href="https://resume-ats-bot.vercel.app"><img src="https://img.shields.io/badge/Live_demo-000000?style=flat-square&logo=vercel&logoColor=white" alt="Live demo" /></a>
<a href="https://github.com/Anuruddh-Pratap/resume-ats-bot"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>

<details>
<summary><b>How it works</b></summary>
<br/>

- **Multi-agent pipeline:** a gap analyst, an interviewer and a rewriter, each with one job and JSON output
- **Format-preserving rewrite:** text is written back paragraph by paragraph into the original .docx
- **Output validated by code:** a rewrite with the wrong line count gets one self-correction attempt, otherwise it's rejected
- **Accounts and credits:** 2 free resumes, then Razorpay credit packs with idempotent webhook handling
- **Stack:** Django 5, PostgreSQL (Neon), python-docx, Anthropic SDK, Razorpay, Vercel

</details>

</td>
<td width="50%" valign="top">

### 💰 [Expense Tracker](https://github.com/Anuruddh-Pratap/expense-tracker)

A personal finance app: income and expenses, categories, monthly budgets, charts, reports and CSV/Excel export, plus an AI assistant that answers questions about your own spending.

<a href="https://expense-tracker-omega-ten-64.vercel.app"><img src="https://img.shields.io/badge/Live_demo-000000?style=flat-square&logo=vercel&logoColor=white" alt="Live demo" /></a>
<a href="https://github.com/Anuruddh-Pratap/expense-tracker"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>

<details>
<summary><b>How it works</b></summary>
<br/>

- **REST API:** Django REST Framework with JWT, rotating refresh tokens and real logout through a token blacklist
- **AI assistant:** Claude tool calling, where every figure comes from a database query on the user's own data
- **Business logic in services/selectors:** views stay thin, and ownership is enforced on every query
- **Money is `Decimal` end to end:** never `float`
- **Stack:** Django 5.2, DRF, PostgreSQL, Chart.js, Bootstrap 5, Swagger docs, pytest

</details>

</td>
</tr>
</table>

## 🛠️ Tech I work with

<details open>
<summary><b>Backend & data</b></summary>
<br/>

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
<img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
<img src="https://img.shields.io/badge/Django_REST_Framework-A30000?style=flat-square&logo=django&logoColor=white" alt="DRF" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT" />
<img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />

</details>

<details>
<summary><b>AI</b></summary>
<br/>

<img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Claude API" />
<img src="https://img.shields.io/badge/Tool_calling-D97757?style=flat-square" alt="Tool calling" />
<img src="https://img.shields.io/badge/Multi--agent_pipelines-D97757?style=flat-square" alt="Multi-agent pipelines" />

</details>

<details>
<summary><b>Frontend & mobile</b></summary>
<br/>

<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white" alt="Bootstrap" />
<img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js" />
<img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
<img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" />

</details>

<details>
<summary><b>Tooling & deployment</b></summary>
<br/>

<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" />
<img src="https://img.shields.io/badge/Neon-00E599?style=flat-square&logo=neon&logoColor=black" alt="Neon" />
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />

</details>

---

<div align="center">
  <sub>💡 Click any <b>▸ section</b> above to expand it.</sub>
</div>
