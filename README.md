<h1 align="center">Mohit Kumar</h1>

<p align="center">
  <b>I build AI systems that show their work, and stay safe when the AI gets it wrong.</b><br>
  AI agents · RAG · ML forecasting · full-stack products, tested and deployed
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohitks2609/"><img src="https://img.shields.io/badge/LinkedIn-Mohit%20Kumar-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:mohitks2609@gmail.com"><img src="https://img.shields.io/badge/Email-mohitks2609%40gmail.com-555555?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Open%20to-2027%20internships-2DA44E?style=flat-square" alt="Open to 2027 internships">
  <img src="https://img.shields.io/badge/Based%20in-New%20Delhi-555555?style=flat-square" alt="Based in New Delhi">
</p>

---

Third-year B.Tech AI & Data Science student at VIPS-TC, New Delhi (GGSIPU, 2024–2028, CGPA 8.45). I take projects from the database schema to the live URL, on my own: every project below has an automated test suite and CI on every push, and three of them are live.

- **SDE Intern, Zomakarb AI Solutions** (Jul – Sep 2026): built the company's internal RAG document assistant solo, end to end, and deployed it for the team
- **1,600+ automated tests** across Java, Python and TypeScript in the projects below
- **Every result published**, including the ones that miss their target

## Selected work

<table>
<tr>
<td width="44%" valign="top">
<a href="https://github.com/mKs2609/casewright"><img src="https://raw.githubusercontent.com/mKs2609/casewright/main/docs/images/dashboard.png" alt="Casewright dashboard showing an investigation, its evidence and actions waiting for approval"></a>
</td>
<td valign="top">
<h3>Casewright</h3>
<b>An AI security analyst that can investigate, but never act alone.</b>
<br><br>
Investigates suspicious emails, logins and call transcripts with read-only tools, backs every verdict with evidence, explains it for experts and non-experts, and waits for a human before any risky action.
<ul>
<li>Layered defences built to hold even if the AI model is fully hijacked: a read-only tool allow-list, a risk score the AI cannot lower, human approval, and a signed append-only audit log</li>
<li>A red-team probe on the dashboard replays a hijacked model's attacks live, and every attempt is refused or overruled</li>
<li>Accuracy measured on 100 labelled incidents with a held-out set, and published even where it misses its target</li>
<li>1,148 tests across three services; every pull request also runs CodeQL, OSV-Scanner and gitleaks, and boots the whole system in containers on x86 and ARM</li>
</ul>
<code>Java</code> <code>Spring Boot</code> <code>Python</code> <code>FastAPI</code> <code>React</code> <code>TypeScript</code> <code>PostgreSQL</code> <code>Docker</code>
<br><br>
<a href="https://codespaces.new/mKs2609/casewright?quickstart=1"><b>Try it</b></a> · <a href="https://github.com/mKs2609/casewright"><b>Code</b></a> · <a href="https://github.com/mKs2609/casewright/blob/main/docs/EVALUATION.md"><b>Evaluation</b></a> · <a href="https://github.com/mKs2609/casewright/blob/main/SECURITY.md"><b>Security</b></a> · <a href="https://github.com/mKs2609/casewright/actions/workflows/ci.yml"><img src="https://github.com/mKs2609/casewright/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
</td>
</tr>
<tr>
<td width="44%" valign="top">
<a href="https://setu-ner-web.vercel.app"><img src="https://raw.githubusercontent.com/mKs2609/setu_ner/master/docs/images/map.jpg" alt="SetuNER map of road accessibility in Cachar, Assam"></a>
</td>
<td valign="top">
<h3>SetuNER</h3>
<b>Which roads in flood-prone Assam will still be passable tomorrow?</b>
<br><br>
A forecasting and relief-logistics system built on live government flood reports, satellite rainfall and terrain data.
<ul>
<li>Scores 110,000+ road segments, refreshed every morning by an automated pipeline</li>
<li>Onset AUC 0.71 on a held-out monsoon season, against 0.50 for the "same as today" baseline</li>
<li>Relief planner written as a linear program that reports which constraint is limiting: stock, trucks or reachability</li>
<li>324 API tests, 28 web tests, and outside-in alerting that emails me when a feed goes stale</li>
</ul>
<code>Python</code> <code>FastAPI</code> <code>PostGIS</code> <code>OR-Tools</code> <code>Next.js</code> <code>MapLibre</code> <code>Docker</code>
<br><br>
<a href="https://setu-ner-web.vercel.app"><b>Live app</b></a> · <a href="https://github.com/mKs2609/setu_ner"><b>Code</b></a> · <a href="https://github.com/mKs2609/setu_ner/actions/workflows/ci.yml"><img src="https://github.com/mKs2609/setu_ner/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
</td>
</tr>
<tr>
<td width="44%" valign="top">
<a href="https://rag-assistant-gamma.vercel.app"><img src="https://raw.githubusercontent.com/mKs2609/rag-assistant/main/docs/images/chat.png" alt="RAG Assistant answering a question with a verified chart and citations"></a>
</td>
<td valign="top">
<h3>RAG Assistant</h3>
<b>Document Q&amp;A that still works when a second team logs in.</b>
<br><br>
A multi-tenant platform that answers questions from your own documents and checks every citation against its source.
<ul>
<li>Hybrid retrieval: pgvector similarity merged with Postgres full-text search</li>
<li>Workspace isolation enforced by Row-Level Security on every table and the storage bucket</li>
<li>Built-in evaluation harness that scores retrieval and answer accuracy across runs</li>
<li>One GIN index cut keyword search from 1,716 ms to 311 ms on 20,000 chunks</li>
</ul>
<code>TypeScript</code> <code>Next.js</code> <code>Supabase</code> <code>PostgreSQL</code> <code>pgvector</code> <code>Gemini</code> <code>Voyage AI</code>
<br><br>
<a href="https://rag-assistant-gamma.vercel.app"><b>Live demo</b></a> · <a href="https://github.com/mKs2609/rag-assistant"><b>Code</b></a> · <a href="https://github.com/mKs2609/rag-assistant/actions/workflows/ci.yml"><img src="https://github.com/mKs2609/rag-assistant/actions/workflows/ci.yml/badge.svg" alt="CI status"></a>
</td>
</tr>
<tr>
<td width="44%" valign="top">
<a href="https://burnout-buster-tp2wbhw5ctpsd3ggy8yzlc.streamlit.app/"><img src="https://raw.githubusercontent.com/mKs2609/burnout-buster/main/docs/screenshots/analytics.png" alt="Burnout Buster analytics dashboard for counselors"></a>
</td>
<td valign="top">
<h3>Burnout Buster</h3>
<b>An early warning for counselors, before a student has to ask for help.</b>
<br><br>
A three-minute wellness check-in for students and a risk dashboard for the counselors who support them.
<ul>
<li>Monotonic gradient-boosting models: more sleep or more support can never raise a risk score</li>
<li>About 83% accuracy on 1,000 held-out students (the training data is simulated, and the app says so)</li>
<li>74 tests covering the model's guarantees, storage and UI flows</li>
</ul>
<code>Python</code> <code>scikit-learn</code> <code>Streamlit</code> <code>SQLAlchemy</code> <code>PostgreSQL</code>
<br><br>
<a href="https://burnout-buster-tp2wbhw5ctpsd3ggy8yzlc.streamlit.app/"><b>Live demo</b></a> · <a href="https://github.com/mKs2609/burnout-buster"><b>Code</b></a> · <a href="https://github.com/mKs2609/burnout-buster/actions/workflows/tests.yml"><img src="https://github.com/mKs2609/burnout-buster/actions/workflows/tests.yml/badge.svg" alt="Tests status"></a>
</td>
</tr>
</table>

## How I work

**I design for the AI being wrong.** Casewright assumes its own model can be hijacked by the text it reads, so every decision with consequences is made by code the model cannot change, or by a person. [Agent design →](https://github.com/mKs2609/casewright/blob/main/docs/AGENT_DESIGN.md)

**I measure before I optimise.** Sending scanned pages to OCR in parallel looked like the obvious speed-up. Measured on a 23-page scan, it took 252 seconds against 34 one batch at a time, so the pipeline runs sequentially. [Engineering decisions →](https://github.com/mKs2609/rag-assistant#engineering-decisions)

**I publish the results that don't flatter me.** SetuNER grades every forecast against a baseline once the outcome is known, and shows its live track record even when it is losing. [Results, stated honestly →](https://github.com/mKs2609/setu_ner#results-stated-honestly)

**I write down why.** Casewright and SetuNER keep numbered decision records for every significant choice, including the ones that record a failure. [Decision records →](https://github.com/mKs2609/casewright/blob/main/docs/DECISIONS.md)

## Toolbox

| | |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, Java, SQL |
| **Backend** | FastAPI, Spring Boot, Flask, Next.js API routes, REST |
| **Frontend** | React, Next.js, Tailwind CSS, Streamlit |
| **AI and data** | LLM agents and tool calling, RAG, embeddings, scikit-learn, Pandas, NumPy, OR-Tools |
| **Databases** | PostgreSQL, pgvector, PostGIS, Supabase, SQLite |
| **Security** | OWASP-style hardening, JWT and refresh-token rotation, Argon2, prompt-injection defences, CodeQL, gitleaks |
| **Testing and delivery** | pytest, JUnit, Vitest, Playwright, GitHub Actions, Docker, Vercel, Render |
| **AI-assisted development** | Claude Code |

## Right now

- **Try Casewright yourself:** one click runs the whole system in your own [GitHub Codespace](https://codespaces.new/mKs2609/casewright?quickstart=1), with made-up attack scenarios to fire and nothing real ever blocked
- **Looking for** a software engineering or AI engineering internship in 2027: [mohitks2609@gmail.com](mailto:mohitks2609@gmail.com)

<sub>Certifications: IBM SkillsBuild ([Build an AI Agent](https://www.credly.com/go/qDTQDkTv), [Craft Precise Prompts](https://www.credly.com/go/xZLCrnDe)) · Anthropic [Claude 101](https://github.com/mKs2609/mKs2609/blob/main/certificates/certificate-anthropic.pdf) · Forage job simulations ([Deloitte Cyber Security](https://github.com/mKs2609/mKs2609/blob/main/certificates/Cyber_job_Deloitte_certificate.pdf), [Tata GenAI Data Analytics](https://github.com/mKs2609/mKs2609/blob/main/certificates/genai_tata_jobsimulation_certificate.pdf))</sub>
