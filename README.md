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

<table>
  <tr>
    <td align="center" width="64"><img src="assets/placentek.png" width="40" alt="Placentek"></td>
    <td><b>Full-Stack Developer</b><br>Placentek</td>
    <td>Jul 2026 – Present</td>
  </tr>
  <tr>
    <td align="center" width="64"><img src="assets/arbisoft.png" width="40" alt="Arbisoft"></td>
    <td><b>AI-Focused Software Engineering Intern</b><br>Arbisoft</td>
    <td>Aug 2026 – Oct 2026</td>
  </tr>
  <tr>
    <td align="center" width="64"><img src="https://skillicons.dev/icons?i=aws" width="40" alt="AWS"></td>
    <td><b>AI Lead</b><br>AWS Student Builder Group, COMSATS</td>
    <td>Sep 2026 – Present</td>
  </tr>
</table>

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

<table>
  <tr>
    <td><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=ts,js,py,dart,cpp" height="40" alt="TypeScript, JavaScript, Python, Dart, C++"></td>
  </tr>
  <tr>
    <td><b>Frontend</b></td>
    <td><img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,flutter" height="40" alt="React, Next.js, Tailwind CSS, Flutter"></td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td><img src="https://skillicons.dev/icons?i=nodejs,express,postgres,mongodb,redis,prisma" height="40" alt="Node.js, Express, PostgreSQL, MongoDB, Redis, Prisma"></td>
  </tr>
  <tr>
    <td><b>Cloud &amp; DevOps</b></td>
    <td><img src="https://skillicons.dev/icons?i=docker,azure,aws,vercel,githubactions" height="40" alt="Docker, Azure, AWS, Vercel, GitHub Actions"></td>
  </tr>
  <tr>
    <td><b>AI</b></td>
    <td>
      <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI">
      <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude">
      <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
      <img src="https://img.shields.io/badge/Groq-F55036?style=for-the-badge" alt="Groq">
      <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
      <img src="https://img.shields.io/badge/MCP-111827?style=for-the-badge&logo=anthropic&logoColor=white" alt="MCP">
      <img src="https://img.shields.io/badge/RAG-0F766E?style=for-the-badge" alt="RAG">
    </td>
  </tr>
</table>

<br>

## Education

**BS Computer Science**, COMSATS University Islamabad · 2023 – 2027

**Certifications:** Machine Learning Specialization (DeepLearning.AI) · Introduction to Model Context Protocol (Anthropic) · Google UX Design Professional Certificate<br>
**Awards:** Silver Tier, Google Antigravity AI Seekho 2026
