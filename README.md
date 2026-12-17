<h1 align="center">Hi, I'm atg06 🛡️</h1>

<p align="center">
  <b>Learning cybersecurity by building small defensive tools.</b><br>
  Simple, tested, dependency-free tools that help people find risky settings before attackers do.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Shell-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Shell">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

---

### 🔧 Security tools

| Project | What it does |
|---|---|
| [**sshdlint**](https://github.com/atg06/sshdlint) | Finds weak settings in an OpenSSH server config, with severity and line number |
| [**sudoerslint**](https://github.com/atg06/sudoerslint) | Offline sudoers risk checker: finds NOPASSWD ALL, shell-escape commands and risky Defaults |
| [**leakwatch**](https://github.com/atg06/leakwatch) | Finds hardcoded secrets (API keys, tokens, private keys) and redacts them in the output |
| [**config-audit-tools**](https://github.com/atg06/config-audit-tools) | Read-only checks for risky git, SSH and npm settings, email spoofing records, disguised files, lookalike domains and risky inbox rules |
| [**headercheck**](https://github.com/atg06/headercheck) | Checks a website's HTTP security headers and suggests fixes |
| [**hashwatch**](https://github.com/atg06/hashwatch) | Saves SHA-256 baselines and detects changed files |
| [**permcheck**](https://github.com/atg06/permcheck) | Finds world-writable files and loose private-key permissions |
| [**passkit**](https://github.com/atg06/passkit) | Checks password strength and generates secure passwords |
| [**envdiff**](https://github.com/atg06/envdiff) | Compares `.env` files and reports missing or extra keys |
| [**security-skills**](https://github.com/atg06/security-skills) | Claude skills for phishing triage, leaked-secret response, suspicious-file triage and more |

### 🔬 Scanners and developer tools

| Project | What it does |
|---|---|
| [**zirh**](https://github.com/atg06/zirh) | Offline, template-driven security scanner for repos, CI/CD, containers, IaC and AI-agent configs |
| [**kalkan**](https://github.com/atg06/kalkan) | Rule-based offline scanner for secrets, infrastructure mistakes and risky dependencies |
| [**nobetci**](https://github.com/atg06/nobetci) | YAML-template security posture audit tool shipped as one Go binary |
| [**vigil**](https://github.com/atg06/vigil) | Single-binary Go security assessment tool with scope-enforced network commands |
| [**promptlint**](https://github.com/atg06/promptlint) | ESLint for LLM prompts: offline linter for ambiguity and injection-prone templates |
| [**probemcp**](https://github.com/atg06/probemcp) | Test runner and conformance checker for MCP servers |
| [**ctxforge**](https://github.com/atg06/ctxforge) | Query-aware, token-budgeted context packer for LLMs |
| [**agentbisect**](https://github.com/atg06/agentbisect) | git bisect for AI coding-agent sessions: find the edit that broke your tests |
| [**whoflaked**](https://github.com/atg06/whoflaked) / [**flakeproof**](https://github.com/atg06/flakeproof) | Find flaky tests, the test that breaks them, and quarantine them |
| [**gitseismo**](https://github.com/atg06/gitseismo) / [**strata**](https://github.com/atg06/strata) | Hotspots, hidden coupling and knowledge risk in git history; one offline HTML report |
| [**spectrace**](https://github.com/atg06/spectrace) / [**firstglance**](https://github.com/atg06/firstglance) | Trace requirement IDs to code and tests; audit your README like a first-time visitor |
| [**atg-docdiff**](https://github.com/atg06/atg-docdiff) | git diff for Excel, Word and PowerPoint |

### 🧰 Everyday tools

| Project | What it does |
|---|---|
| [**backup-proof**](https://github.com/atg06/backup-proof) | Checks that a backup really restores: sample restore, compare and a plain verdict |
| [**undo-ai**](https://github.com/atg06/undo-ai) | Undo button for AI tools that edit your files: snapshot, plain-language change report, one-command restore |
| [**token-diet**](https://github.com/atg06/token-diet) | Shrinks web pages, logs and JSON before they go to an AI model: fewer tokens, same meaning |
| [**excel-explain**](https://github.com/atg06/excel-explain) | Explains in plain language what changed between two Excel, Word or CSV files, cell by cell |
| [**einvoice-bridge**](https://github.com/atg06/einvoice-bridge) | Reads, checks and converts e-invoices between Turkey's e-Fatura (UBL-TR) and Peppol BIS 3.0 |

### 🖥️ Apps

| Project | What it does |
|---|---|
| [**atg-panel**](https://github.com/atg06/atg-panel) | Windows system monitor panel with an in-game overlay, second-monitor and phone views, as a native desktop app |

All projects are open source (the licence is stated in each repository) and ship with tests. Everything runs locally: no telemetry, no data leaves your machine.

> **Install only from GitHub.** I have no npm or PyPI account, so none of these tools is published there. A package with the same name on npm or PyPI is not mine. Each README shows how to install straight from its GitHub repository.

### 🎯 Current focus

- **Social engineering defense:** phishing triage, email authentication (SPF, DKIM, DMARC)
- **Secure configuration:** SSH, git and web server hardening
- **Open source:** small, tested fixes to security projects

### 🧭 How I work

- **Defensive side only.** I report vulnerabilities privately, following each project's security policy.
- **Quality over quantity.** Every change is tested; anything I could not test is stated clearly.
- **Respect maintainers' time.** Focused changes, no noise.

### 💬 Let's talk

Questions, ideas or feedback on a tool? Start a thread in [Discussions](https://github.com/atg06/atg06/discussions).

<p align="center">⭐ If something here helped you, a star is always appreciated.</p>
