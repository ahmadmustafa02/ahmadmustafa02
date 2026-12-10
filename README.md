<div align="center">

# Ahmad Mustafa

**Software Engineer · Full-Stack & AI**

I build production web applications end to end, from React and Next.js frontends to Node.js and PostgreSQL backends,<br>
and I build AI systems on top of them: LLM agents, RAG pipelines, and the evaluation and security tooling that makes them reliable.

<br>

<a href="https://ahmadmustafa.me"><img src="https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/ahmadmustafabutt"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="mailto:ahmadmustafabutt.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

</div>

<br>

## Experience

| Role | Company | Period |
| :--- | :--- | :--- |
| **Full-Stack Developer** | Placentek | Jul 2026 – Present |
| **AI-Focused Software Engineering Intern** | Arbisoft | Aug 2026 – Oct 2026 |
| **AI Lead** | AWS Student Builder Group, COMSATS | Sep 2026 – Present |

- **Placentek:** shipped a production RAG shopping assistant for a WooCommerce store and cut average API response time by about 35% through indexed PostgreSQL queries.
- **Arbisoft:** completed the AI-focused engineering program, covering full-stack web, agents, MCP, and multi-agent orchestration, and built Warrant as the capstone. [Internship work →](https://github.com/ahmadmustafa02/arbisoft-internship-2026)

<br>

## Open Source

Merged contributions to **[Pipedream](https://github.com/PipedreamHQ/pipedream)**, an API integration platform (now part of Workday) with 11k+ stars and 1,000+ integrated apps.

| Pull request | Impact |
| :--- | :--- |
| [**Migrate Adobe PDF Services extract actions to SDK v4**](https://github.com/PipedreamHQ/pipedream/pull/21505) | Fixed text and table extraction that was failing on every call because of a hidden SDK version mismatch. I traced the root cause with the person who reported it and migrated the component to the new SDK. |
| [**Add Jira Download Attachment action**](https://github.com/PipedreamHQ/pipedream/pull/21452) | Added a new Jira action, which went through several rounds of maintainer review on security, performance, and documentation before it was merged. |

<br>

## Featured Projects

### [Warrant](https://github.com/ahmadmustafa02/warrant)

<a href="https://warrant-lab.vercel.app/"><img src="https://img.shields.io/badge/Live_Lab-0F172A?style=flat-square&logo=vercel&logoColor=white" alt="Live lab"></a>
<a href="https://www.npmjs.com/package/@warrant-lab/guard"><img src="https://img.shields.io/badge/npm-@warrant--lab/guard-CB3837?style=flat-square&logo=npm&logoColor=white" alt="npm guard"></a>
<a href="https://www.npmjs.com/package/@warrant-lab/cli"><img src="https://img.shields.io/badge/npm-@warrant--lab/cli-CB3837?style=flat-square&logo=npm&logoColor=white" alt="npm cli"></a>
<a href="https://www.youtube.com/watch?v=OS3QPNc5T-A"><img src="https://img.shields.io/badge/Demo-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="Demo video"></a>

An open-source security layer that stops AI agents from being hijacked by malicious instructions hidden in the content they process. It attacks the agent in a sandbox to find weaknesses, then strictly controls which actions the agent is allowed to take.

- Built a CLI proxy and a framework-free TypeScript guard that intercepts every sensitive tool call and enforces permissions taken only from the user's original request.
- Designed a measured adversarial lab with 60 tuned attacks across six families, 24 benign tasks, and 15 held-out attacks. It reports attack-stop and benign-pass rates together, because either one alone is misleading.
- **60 / 60 attacks stopped** with the guard on (17 / 60 hijacked with it off), and **15 / 15** on a held-out set that was never used to tune the rules.

`TypeScript` `Node.js` `Next.js` `PostgreSQL` `pnpm monorepo`

### [CodePulse](https://github.com/ahmadmustafa02/CodePulse)

<a href="https://getcodepulse.vercel.app/"><img src="https://img.shields.io/badge/Live_App-0F172A?style=flat-square&logo=vercel&logoColor=white" alt="Live app"></a>

A production-style GitHub App that reviews pull requests through an event-driven pipeline, defends against prompt injection, and tracks its own review quality with an evaluation harness.

- Built an async review pipeline on BullMQ and Redis with HMAC-verified webhooks, retry and dead-letter handling, and full data isolation between GitHub App installations.
- Engineered a prompt-injection gate that runs before the LLM (embeddings with a logistic classifier), plus an adversarial evaluation harness that measures catch rate by attack category on a live security dashboard.
- Chose the production review model through a same-day comparison on a 50-case labeled benchmark, weighing precision and false positives rather than recall alone.
- Built a Trace Viewer that shows each review job's execution step by step and automatically points to the step that failed.

`React` `TypeScript` `Node.js` `Express` `PostgreSQL` `Redis` `Groq`

<br>

## Research

- **[Dependency Vulnerabilities in AI-Agent Pull Requests](https://github.com/ahmadmustafa02/ai-agent-dependency-vulns)**: an empirical study of 17,727 merged pull requests. AI-agent changes were about twice as likely as human changes to introduce a known-vulnerable dependency (odds ratio 2.06, 95% CI 1.76–2.41).
- **[Cross-Project Vulnerability Detection](https://github.com/ahmadmustafa02/cross-project-vulnerability-detection)**: classical ML models and CodeBERT, evaluated across nine open-source projects, measuring how well predictions and explanations hold up when the model moves to a new project.

<br>

## Tech Stack

**Languages:** TypeScript, JavaScript, Python, Dart, C++<br>
**Frontend:** React, Next.js, Tailwind CSS, React Native, Flutter<br>
**Backend:** Node.js, Express, PostgreSQL, MongoDB, Redis, Prisma, BullMQ<br>
**AI:** LLM agents and tool calling, MCP, RAG, embeddings, LangChain, OpenAI, Claude, Gemini, Groq<br>
**Cloud & DevOps:** Docker, Azure, Vercel, GitHub Actions

<br>

## Education

**BS Computer Science**, COMSATS University Islamabad · 2023 – 2027

**Certifications:** Machine Learning Specialization (DeepLearning.AI) · Introduction to Model Context Protocol (Anthropic) · Google UX Design Professional Certificate<br>
**Awards:** Silver Tier, Google Antigravity AI Seekho 2026
