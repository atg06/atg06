# 👋 Hi, I'm atg06

**I'm learning cybersecurity, and building as I learn.**

I started out of curiosity, and I'm trying to get a little better every day.
I see open source as both a school and a meeting place: I learn by diving into
real projects, and by contributing I get to meet people walking the same path.

---

## 🔭 What I'm up to

- 🛡️ **Open source contributions:** Small but solid contributions to
  security-focused projects: tested fixes, missing tests, clearer documentation
- 🧩 **Claude skills:** Useful skills that make repetitive work easier
- 🔧 **Small tools and extensions:** Things that don't exist yet and will
  genuinely make someone's work easier

## 🚀 Projects

### Small Python security tools

Zero dependencies, Python 3.9+, tested, MIT licensed.

| Tool | What it does |
|---|---|
| [leakwatch](https://github.com/atg06/leakwatch) | Finds hardcoded secrets (API keys, tokens, private keys) in files; always redacts them in the output |
| [envdiff](https://github.com/atg06/envdiff) | Compares `.env` files and reports missing or extra keys |
| [hashwatch](https://github.com/atg06/hashwatch) | Tiny file integrity monitor: saves SHA-256 baselines and detects changes |
| [headercheck](https://github.com/atg06/headercheck) | Checks a website's HTTP security headers and suggests fixes |
| [passkit](https://github.com/atg06/passkit) | Password strength checker and secure random password generator |
| [permcheck](https://github.com/atg06/permcheck) | Finds world-writable files and loose private-key permissions (POSIX) |
| [sshdlint](https://github.com/atg06/sshdlint) | Offline hardening checker for OpenSSH `sshd_config`: weak settings with severity and line number |

### [config-audit-tools](https://github.com/atg06/config-audit-tools)

Read-only POSIX `sh` tools that find risky settings. They never print secret values.

| Tool | What it does |
|---|---|
| `git-config-audit` | Flags risky git settings (TLS off, plaintext credentials, tokens in URLs) |
| `ssh-config-audit` | Flags risky SSH client settings (host-key checks off, agent forwarding, weak algorithms) |
| `npmrc-audit` | Flags risky `.npmrc` settings |
| `mail-auth-audit` | Checks SPF, DMARC and DKIM records for a domain |
| `file-disguise-audit` | Finds files pretending to be something else (`invoice.pdf.exe`, fake extensions) |
| `lookalike-domain-audit` | Spots phishing-style lookalike domains in a list of links |
| `inbox-rule-audit` | Finds signs of a hijacked mailbox in exported inbox rules |
| `push-email-guard` | Blocks pushes that would leak a personal email in commit history |

### [security-skills](https://github.com/atg06/security-skills)

Claude skills for everyday defensive work: `phishing-email-triage`, `suspicious-file-triage`,
`leaked-secret-response`, `compromised-mailbox-response`, `payment-change-verification`,
`security-txt`, `scorecard-remediation`, `actions-oidc-migration`.

**Current focus:** social engineering defense (phishing, email authentication)
and defensive reverse engineering (suspicious-file triage).

### 🤝 Open-source contributions

- ✅ [OWASP Cheat Sheet Series #2871](https://github.com/OWASP/CheatSheetSeries/pull/2871) (merged)
- ⏳ Lynis: [#1803](https://github.com/CISOfy/lynis/pull/1803), [#1824](https://github.com/CISOfy/lynis/pull/1824), [#1825](https://github.com/CISOfy/lynis/pull/1825), [#1826](https://github.com/CISOfy/lynis/pull/1826)
- ⏳ Checkov: [#7768](https://github.com/bridgecrewio/checkov/pull/7768)
- ⏳ Scapy: [#5253](https://github.com/secdev/scapy/pull/5253)

---

## 🌱 What I want to learn

- How security vulnerabilities come to exist and how they get fixed
- Reading and understanding the code of real projects
- Thinking from the defensive side: knowing what needs protecting first
- How to write a good security report and a good contribution
- How to communicate respectfully and effectively with maintainers

## 🧭 My promises to myself

- **Quality over quantity.** I aim for 2 contributions every day, but quality
  comes first: a contribution is only worth sending if it's good
- **Stay on the defensive side.** I don't publish vulnerabilities I find; I report
  them privately, following each project's security policy
- **Respect maintainers' time.** Considered, tested contributions, not hasty noise
- **Share what I learn.** When I figure something out, I write it down so it helps others
- **Build without profit in mind.** My goal is to contribute and grow

## 🤝 Ways we could work together

- Contribute to the same project
- Exchange ideas about security or open source
- Give or get feedback on a skill or tool I've built
- Guide newcomers, and listen to those who guide me

## 💬 Let's talk

If you'd like to talk about security, open source, or building something
together, start a conversation in this repo's **Discussions** tab. I'd be
happy to chat 🙌

---

<!-- Enable after GitHub Sponsors approval:
💖 **Support:** [GitHub Sponsors](https://github.com/sponsors/atg06) helps me keep maintaining these tools.
-->

⭐ If you found something useful, a star motivates me.
