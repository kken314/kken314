<div align="center">

# Jirayut Watvisoot

**Computer Engineering Student at Chulalongkorn University · Aspiring AI Engineer**

Building LLM applications, tool-using agents, and the backend systems behind them.

[![GitHub](https://img.shields.io/badge/GitHub-kken314-181717?style=flat-square&logo=github)](https://github.com/kken314)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/jirayut-watvisoot-8558853a6)
[![Email](https://img.shields.io/badge/Email-jwatvisoot%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:jwatvisoot@gmail.com)
![Location](https://img.shields.io/badge/Bangkok%2C%20Thailand-Chulalongkorn%20University-DE5C8E?style=flat-square)

</div>

---

## About Me

I'm a second-year Computer Engineering student at **Chulalongkorn University** (Class of 2029) exploring how Large Language Models, software engineering, and backend architecture fit together in practice.

I learn best by building end-to-end projects rather than stopping at theory—from writing a minimal function-calling coding agent from scratch to containerizing REST APIs with PostgreSQL and deploying multimodal AI web apps. My goal is to grow into an engineer who understands systems under the hood and can ship reliable AI-powered software.

---

## Current Focus

- **AI Engineering:** LLM API integration, structured outputs, tool/function calling, agent loops, and Retrieval-Augmented Generation (RAG)
- **Backend & Systems:** REST API design, relational and document databases, authentication, and containerized deployment
- **Fundamentals:** Data structures, algorithms, and machine learning / deep learning foundations

---

## Featured Projects

| Project | What It Does & Technical Highlights | Tech Stack |
|---|---|---|
| **[Coding Agent](https://github.com/kken314/coding-agent)** | Minimal terminal coding agent built from scratch without agent frameworks. Implements a nested chat/tool-calling loop via the **OpenAI Responses API** (`previous_response_id` state chaining), JSON tool schemas (`list_files`, `read_file`, `write_file`, `run_command`), error recovery passed back to the model, and `y/n` human approval for shell commands. | `Python` `OpenAI API` `uv` |
| **[Personal Expense Tracker API](https://github.com/kken314/Personal-Expense-Tracker-API)** | Multi-user expense and category REST API with **JWT authentication** (`PyJWT` + `bcrypt`), Pydantic v2 validation, per-user query isolation, and referential-integrity checks. Packaged with **Docker Compose** (`FastAPI` + `postgres:16-alpine` with healthchecks). | `Python` `FastAPI` `SQLAlchemy` `PostgreSQL` `Docker` |
| **[Prompt Prung — AI Recipe Finder](https://github.com/kken314/ai-recipe-finder)**<br>([Live Demo](https://prompt-prung-five.vercel.app)) | Full-stack web app that identifies ingredients from food photos via **Gemini 2.5 Flash** (using `responseSchema` for structured JSON output and 429 retry handling) and matches recipes with Spoonacular. Includes JWT auth, saved favorites, and a MongoDB-backed per-user rate limiter. | `Node.js` `Express` `Gemini API` `MongoDB` `Vercel` |
| **[LeetCode Problem Archive](https://github.com/kken314/leetcode-solutions)** | **128** algorithm and data structure solutions (75 Easy, 50 Medium, 3 Hard) across **123 Python** and **48 C++** implementations. Synced with GitHub Actions and indexed by a custom Python README generator. | `Python` `C++` `GitHub Actions` |

<details>
<summary>Other public work</summary>

- **[merge-sorted-collections](https://github.com/kken314/merge-sorted-collections)** — TypeScript implementation of a 3-way sorted array merge without built-in `.sort()`, verified with a 10-case **Vitest** unit test suite.

</details>

---

## Tech Stack

Technologies are grouped by where I have applied them so far.

| Area | Used in Public Projects | Coursework & Currently Exploring |
|---|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) |
| **AI & Data** | ![OpenAI API](https://img.shields.io/badge/OpenAI_Responses_API-412991?style=flat-square&logo=openai&logoColor=white) ![Google Gemini](https://img.shields.io/badge/Google_Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white) | ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) `RAG` `ML/DL` |
| **Backend & DB** | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) `JWT` | `System Design` `Alembic` |
| **Tools** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) `uv` `Vitest` | `pytest` `Linux` |

---

## Education

**Chulalongkorn University** — Bangkok, Thailand  
B.Eng. in Computer Engineering · 2nd-Year Undergraduate · Expected Graduation: **2029**

---

## Currently Learning

- **Retrieval-Augmented Generation (RAG):** Chunking strategies, embeddings, vector search, and grounded LLM responses
- **AI Agents & Reliability:** Sandboxing, streaming, tool-call evaluation, and retry/guardrail patterns
- **Backend Engineering Craft:** Writing automated test suites (`pytest`), database migrations (`Alembic`), and cleaner system boundaries
- **Machine Learning Foundations:** Building intuition behind model training, evaluation, and classical ML workflows

---

## Connect With Me

Open to **AI Engineering**, **Machine Learning**, and **Software / Backend Engineering** internship opportunities and collaborations.

- **GitHub:** [github.com/kken314](https://github.com/kken314)
- **LinkedIn:** [linkedin.com/in/your-linkedin-handle](https://www.linkedin.com/in/your-linkedin-handle) *(update before publishing)*
- **Email:** [jwatvisoot@gmail.com](mailto:jwatvisoot@gmail.com)

---

<div align="center">
<sub>Learning by building — one system at a time.</sub>
</div>
