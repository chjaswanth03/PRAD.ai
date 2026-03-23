# 🧠 

> A structured client discovery framework for developers — built to capture everything you need before writing a single line of code.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Status](https://img.shields.io/badge/status-active-brightgreen.svg)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

---

## The problem

Most projects fail not because of bad code — but because the wrong thing was built.

Developers jump into building without fully understanding the client's goals, constraints, users, or definition of done. The result: scope creep, missed requirements, budget overruns, and disappointed clients.

**Pro Discovery Checklist** solves this by giving you a battle-tested set of questions to ask before any project kicks off.

---

## What it does

A fully interactive, browser-based discovery tool that:

- Walks you through **12 structured sections** covering every dimension of a software project
- Flags **risk areas automatically** (no auth defined, no timeline, regulated data, etc.)
- Generates a clean **requirements document** you can share with your client
- Exports as **plain text** or **markdown** — ready for Notion, Confluence, GitHub, or email

---

## The 12 sections

| # | Section | Why it matters |
|---|---------|----------------|
| 1 | 🧠 Business understanding | Align on the real problem before building anything |
| 2 | 👥 Users & roles | Define permissions, auth flows, and UI screens |
| 3 | ⚙️ Core features | Separate MVP from nice-to-haves; define scope boundary |
| 4 | 🔄 Data & integrations | Identify APIs, file uploads, and real-time needs |
| 5 | 📱 Platform & tech | Web, mobile, offline — and stack constraints |
| 6 | 🎨 UI / UX expectations | Figma, references, branding, and accessibility |
| 7 | 🔐 Security & compliance | Auth, data sensitivity, and legal requirements |
| 8 | 🚀 Performance & scale | Launch users, growth targets, SLA expectations |
| 9 | 🧪 Testing & quality | Definition of done, testing types, edge cases |
| 10 | 💰 Budget & timeline | Scope, milestones, and realistic delivery windows |
| 11 | 🔧 Maintenance & ownership | Post-delivery owner, admin panel, analytics |
| 12 | 📈 Future vision | 1-year roadmap and monetisation model |

---

## Risk detection

After filling out the checklist, the tool automatically surfaces red and amber flags:

| Flag | Severity |
|------|----------|
| No authentication method defined | 🔴 Red |
| No budget or timeline captured | 🔴 Red |
| Regulated data (financial / health / government) without compliance info | 🟡 Amber |
| Post-delivery ownership not defined | 🟡 Amber |
| Out-of-scope boundary not set | 🟡 Amber |
| No definition of done captured | 🟡 Amber |
| Both iOS and Android selected with no timeline estimate | 🟡 Amber |

---

## Getting started

### Option A — Use it directly (no install)

Open `index.html` in any modern browser. No server, no build step, no dependencies.

```bash
git clone https://github.com/YOUR_USERNAME/pro-discovery-checklist.git
cd pro-discovery-checklist
open index.html
```

### Option B — Serve locally

```bash
npx serve .
# or
python -m http.server 8080
```

---

## Project structure

```
pro-discovery-checklist/
├── index.html          # Main app — single file, zero dependencies
├── README.md           # You are here
├── LICENSE             # MIT
└── exports/            # Sample exported discovery documents
    ├── sample-plain.txt
    └── sample-markdown.md
```

---

## How to use it

1. **Enter project details** — project name, client name, your name, and date at the top
2. **Work through each section** — click to expand, fill in text fields and click chips
3. **Watch the progress bar** — aim for all 12 sections before your client call ends
4. **Hit "Generate discovery document"** — review the full output and risk flags
5. **Export** — copy as plain text or markdown and share with your client

**Pro tip:** Run through this tool *during* your first client call, not after. It keeps the conversation structured and signals professionalism.

---

## Export formats

### Plain text
Clean, readable format. Paste directly into email, Slack, or Notion.

```
DISCOVERY DOCUMENT — My Project
Client: Acme Corp  |  Developer: Jane Dev  |  Date: 2026-03-23
============================================================

1. BUSINESS UNDERSTANDING
----------------------------------------
  Q: What exact problem does this solve?
  A: Manual invoicing takes 3 hours per week per team member...
```

### Markdown
Structured with `##` headers and bold labels — ready for GitHub wikis, Confluence, or any markdown-first tool.

```markdown
# Discovery document — My Project

**Client:** Acme Corp  |  **Developer:** Jane Dev  |  **Date:** 2026-03-23

---

## 1. 🧠 Business understanding

**What exact problem does this solve?**
Manual invoicing takes 3 hours per week...
```

---

## Why this checklist covers what it does

Every section maps to a common project failure mode:

- **Skipping business understanding** → building the right features for the wrong goal
- **Skipping users & roles** → missing auth requirements until late in development
- **Skipping data & integrations** → discovering third-party API costs in week 8
- **Skipping security** → retrofitting auth is 3× more expensive than building it right
- **Skipping budget & timeline** → scope disputes with no documented baseline
- **Skipping definition of done** → "done" means different things to you and your client

---

## Contributing

Pull requests are welcome. If you have questions that have saved you from a bad project, open an issue or submit a PR.

```bash
git checkout -b feature/add-question
# make your changes
git commit -m "feat: add SLA question to scale section"
git push origin feature/add-question
```

Please keep questions concise, actionable, and client-facing — this is a discovery tool, not a technical spec template.

---

## Roadmap

- [ ] Save progress to localStorage
- [ ] PDF export
- [ ] Shareable URL with encoded answers
- [ ] Template presets (SaaS, mobile app, internal tool, e-commerce)
- [ ] Client-facing mode (simplified view for non-technical stakeholders)
- [ ] Notion / Linear integration

---


---

## Author

Built by a developer, for developers — because the best code starts with the right questions.

If this saved your project from going sideways, give it a ⭐
