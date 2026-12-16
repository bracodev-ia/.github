<div align="center">
  <img src="https://raw.githubusercontent.com/bracodev-ia/.github/main/assets/isotipo.jpg" alt="BRACODEV IA Logo" width="110" />
  <h1>🤖 BRACODEV IA (<code>bdev-</code>)</h1>
  <p><strong>AI-Native Developer Tooling, OpenCode Skills, TypeScript Plugins & Automated Code Auditors</strong></p>

  <p>
    <a href="https://braco.dev"><img src="https://img.shields.io/badge/Website-braco.dev-00E5FF?style=flat-square&logo=google-chrome&logoColor=black" alt="Website"></a>
    <a href="https://github.com/bracodev"><img src="https://img.shields.io/badge/Maintainer-@bracodev-181717?style=flat-square&logo=github" alt="Maintainer"></a>
    <a href="mailto:dev@braco.dev"><img src="https://img.shields.io/badge/Contact-dev%40braco.dev-0A66C2?style=flat-square&logo=gmail&logoColor=white" alt="Contact"></a>
    <a href="https://opensource.org/licenses/Apache-2.0"><img src="https://img.shields.io/badge/License-Apache_2.0-D22128?style=flat-square&logo=apache" alt="License"></a>
  </p>
</div>

---

### 🚀 About BRACODEV IA

**BRACODEV IA** is the open-source AI engineering lab of **[BRACODEV (BDEV)](https://braco.dev)**. We build lightweight, deterministic, and high-precision tooling designed to integrate seamlessly into modern AI coding agents (such as **OpenCode**, **Ollama**, and multi-LLM workflows).

Our ecosystem focuses on eliminating repetitive engineering friction—catching database bottlenecks, environment drift, flaky tests, and unsafe migrations before they reach production.

---

### 🧩 Core Ecosystem (`bdev-*`)

| Repository                                                                                          | Type                 | Description                                                                                           |
| :-------------------------------------------------------------------------------------------------- | :------------------- | :---------------------------------------------------------------------------------------------------- |
| [bdev-sql-nplus1-sniffer](https://github.com/bracodev-ia/bdev-sql-nplus1-sniffer)                   | OpenCode Plugin (TS) | Analyzes application logic to detect and resolve SQL N+1 query bottlenecks.                           |
| [bdev-env-drift-auditor](https://github.com/bracodev-ia/bdev-env-drift-auditor)                     | OpenCode Plugin (TS) | Detects discrepancies between environment variables used in source code and `.env.example` templates. |
| [bdev-migration-rollback-verifier](https://github.com/bracodev-ia/bdev-migration-rollback-verifier) | OpenCode Plugin (TS) | Checks database migrations for valid rollback paths and flags destructive schema operations.          |
| [bdev-flaky-fix](https://github.com/bracodev-ia/bdev-flaky-fix)                                     | AI Agent Skill       | Diagnoses non-deterministic test failures and proposes deterministic stabilization fixes.             |
| [llm-agents-compacts](https://github.com/bracodev-ia/llm-agents-compacts)                           | Ollama / OpenCode    | Compact local LLM Modelfiles and helper configurations optimized for coding agents.                   |

---

### 🛠️ Engineering Standards

Every repository under `bracodev-ia` adheres to strict quality and maintainability conventions:

* **Modular Architecture:** Clean separation of concerns following SOLID principles.
* **Agent-Ready Design:** Structured Markdown skills, deterministic CLI outputs, and TypeScript plugins.
* **Bilingual Documentation:** Synchronized `README.md` (English) and `README.es.md` (Spanish).
* **Open Licensing:** Distributed under **Apache License 2.0** with explicit copyright attribution.

---

### 📬 Contact & Collaboration

* **Web & Technical Blog:** [braco.dev](https://braco.dev)
* **Development & Security:** [dev@braco.dev](mailto:dev@braco.dev)
* **Lead Architect:** Brayan Rincón ([@bracodev](https://github.com/bracodev))