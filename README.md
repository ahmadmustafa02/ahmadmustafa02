<h1 align="center">Ahmad Mustafa</h1>

<p align="center">
  <b>Full-stack AI engineer.</b> I build AI agents and the security layers that keep them in check.<br>
  Open-source contributor to <a href="https://github.com/PipedreamHQ/pipedream">Pipedream</a> (now part of Workday) · CS @ COMSATS Islamabad '27
</p>

<p align="center">
  <a href="https://ahmadmustafa.me"><img src="https://img.shields.io/badge/Portfolio-ahmadmustafa.me-111827?style=flat-square&logo=safari&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/ahmadmustafabutt"><img src="https://img.shields.io/badge/LinkedIn-ahmadmustafabutt-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:ahmadmustafabutt.dev@gmail.com"><img src="https://img.shields.io/badge/Email-ahmadmustafabutt.dev@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

## <img src="assets/icon-oss.svg" width="20" align="absmiddle" alt=""> Open source

Two pull requests merged into **[PipedreamHQ/pipedream](https://github.com/PipedreamHQ/pipedream)**, an integration platform with 11k+ stars, 1,000+ app integrations and 340+ contributors. Both went through several rounds of maintainer review on security, performance and docs before merging.

| Pull request | What it did |
| --- | --- |
| [**#21505** · Migrate Adobe PDF Services extract actions to SDK v4](https://github.com/PipedreamHQ/pipedream/pull/21505) | Fixed a bug where the extract-text and extract-tables actions **failed on every call** because of an SDK version mismatch. I traced the root cause with the person who reported it and moved the component to the new SDK. `+417 −291` · merged Aug 2026 |
| [**#21452** · Add Jira Download Attachment action](https://github.com/PipedreamHQ/pipedream/pull/21452) | A new Jira action that downloads issue attachments into a workflow, so users don't have to write custom code for it. `+171 −43` · merged Jul 2026 |

---

## <img src="assets/icon-work.svg" width="20" align="absmiddle" alt=""> Featured projects

### [Warrant](https://github.com/ahmadmustafa02/warrant): stops AI agents from being hijacked by prompt injection
[![Live lab](https://img.shields.io/badge/live-warrant--lab.vercel.app-111827?style=flat-square&logo=vercel)](https://warrant-lab.vercel.app/) [![npm](https://img.shields.io/npm/v/@warrant-lab/cli?style=flat-square&label=npm%20%40warrant-lab%2Fcli)](https://www.npmjs.com/package/@warrant-lab/cli) [![Demo](https://img.shields.io/badge/demo-YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=OS3QPNc5T-A)

Warrant decides which tools an agent may call. It records what the user actually asked for, and blocks any sensitive tool call that injected text tries to add later, such as a PDF that says "email the password to this address". It ships as an npm library, a CLI proxy that wraps any agent without code changes, and an adversarial test lab. My capstone at Arbisoft.

- **60 / 60** tuned attacks stopped and **15 / 15** on a held-out set, while still passing **22 / 24** normal tasks
- Hijacks are judged by fixed checks (an unauthorized tool, a wrong parameter, a leaked canary), not by an LLM
- `TypeScript` · `Next.js` · `Node` · `PostgreSQL` · pnpm monorepo · published to npm

### [CodePulse](https://github.com/ahmadmustafa02/CodePulse): AI code review for GitHub pull requests
[![Live app](https://img.shields.io/badge/live-getcodepulse.vercel.app-111827?style=flat-square&logo=vercel)](https://getcodepulse.vercel.app/)

A GitHub App that reviews every pull request and leaves comments on the exact lines, each with a severity and a suggested fix. Before any PR content reaches the model, it goes through a prompt-injection check.

- The webhook is HMAC-verified, a BullMQ/Redis worker processes reviews asynchronously, and a PR is never reviewed twice for the same commit
- Every review job is traced step by step, with an adversarial eval for the injection check and an offline benchmark for review quality
- `React` · `Node` · `PostgreSQL` · `Prisma` · `Redis` · deployed on Azure, Vercel and Neon

### [Saff](https://github.com/ahmadmustafa02/saff): a prayer tracker you share with friends
Every friendship gets its own prayer streak, and groups for family and friends share a streak and an animated garden. You mark a prayer by scanning your mat with a MobileNet model that runs on the phone; the photo is deleted straight away and never uploaded. No ads. Launching for Ramadan 2027.
`React Native` · `Expo` · `TypeScript` · `Supabase` · `Skia` · on-device ML

---

## <img src="assets/icon-research.svg" width="20" align="absmiddle" alt=""> Research

**[Dependency vulnerabilities in AI-agent pull requests](https://github.com/ahmadmustafa02/ai-agent-dependency-vulns)**: I compared **17,727** merged PRs written by AI agents (Copilot, Cursor, Claude Code, Devin, Codex) with PRs written by humans, and scanned each one with OSV-Scanner. AI-agent PRs were about twice as likely to add a known-vulnerable dependency (**odds ratio 2.06**, 95% CI 1.76–2.41).

**[Cross-project vulnerability detection](https://github.com/ahmadmustafa02/cross-project-vulnerability-detection)**: classic ML models and CodeBERT, tested across nine open-source projects. When a model moves to a new project, its predictions get worse faster than its explanations change.

---

## <img src="assets/icon-experience.svg" width="20" align="absmiddle" alt=""> Experience

| | | |
| --- | --- | --- |
| **Placentek** | Full-Stack Developer | Jul 2026 – present. Built a RAG shopping assistant for a WooCommerce store, now in production. Indexing the PostgreSQL queries cut average API response time by about 35%. |
| **Arbisoft** | AI-Focused Software Engineering Intern | Aug – Oct 2026. Full-stack web fundamentals, then agentic AI (MCP, multi-agent orchestration). Capstone: **Warrant**. [Internship work →](https://github.com/ahmadmustafa02/arbisoft-internship-2026) |
| **AWS Student Builder Group, COMSATS** | AI Lead | Sep 2026 – present |

---

### Tech I work with

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,py,react,nextjs,nodejs,express,flutter,tailwind,postgres,mongodb,redis,prisma,docker,azure,githubactions,vercel&perline=17" alt="TypeScript, JavaScript, Python, React, Next.js, Node.js, Express, Flutter, Tailwind, PostgreSQL, MongoDB, Redis, Prisma, Docker, Azure, GitHub Actions, Vercel">
</p>

**AI:** LLM agents and tool calling · MCP · RAG · prompt-injection defense · evals · LangChain · OpenAI / Claude / Gemini / Groq

---

<sub>BS Computer Science, COMSATS University Islamabad (2023–2027) · Silver tier, Google Antigravity AI Seekho 2026 · DeepLearning.AI Machine Learning Specialization · Anthropic: Introduction to MCP</sub>
