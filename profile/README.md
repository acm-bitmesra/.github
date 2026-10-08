# ACM BIT Mesra

**ACM Student Chapter · Birla Institute of Technology, Mesra**

> Build. Compete. Create.

Official chapter presence for the ACM community at BIT Mesra, covering competitive programming, hackathons, software engineering, open source, technical learning, research, and student developer communities.

---
[![Visitors](https://api.visitorbadge.io/api/combined?path=https%3A%2F%2Fgithub.com%2Facm-bitmesra&countColor=%23263759&style=flat-square&labelStyle=upper)](https://visitorbadge.io/status?path=https%3A%2F%2Fgithub.com%2Facm-bitmesra)
---

## Explore ACM BIT Mesra

- 🌐 Website: https://acmbitm.campsy.app
- 💻 GitHub: https://github.com/acm-bitmesra
- 💼 LinkedIn: https://www.linkedin.com/company/acmbitm/
- 📸 Instagram: https://www.instagram.com/acmbitm
- ✉️ Email: acm@bitmesra.ac.in
- 🏫 BIT Mesra: https://www.bitmesra.ac.in

## What We Do

### Competitive Programming
Algorithms, data structures, dynamic programming, graphs, contest mathematics, contest practice, editorials, and ICPC-oriented preparation.

### Hackathons & Product Building
Rapid prototyping, system architecture, full-stack development, APIs, cloud deployment, UI/UX, technical pitching, and teamwork. Our flagship hackathon ecosystem includes **Hack-A-Bit**.

### Technical Workshops
Peer-led learning around C++, systems, Linux, web engineering, databases, core computer science, software architecture, and developer tooling.

### Open Source
Git/GitHub, issue triage, pull requests, code review, documentation, testing, upstream contribution, GSoC/fellowship preparation, and maintainer practices.

### AI, Systems & Research
Exploration of artificial intelligence, machine learning, open models, distributed systems, architecture, research, and technical experimentation.

## Major Initiatives

| Initiative | Focus |
|---|---|
| **Hack-A-Bit** | Student hackathon & rapid prototyping |
| **CodeZilla** | Competitive programming |
| **Code Quotient Monthly (CQM)** | Recurring coding practice |
| **ICPC Preparation** | Team-based competitive programming |
| **Open Source Sprints** | Git, GitHub & contribution skills |
| **Technical Workshops** | Practical computing education |
| **Technical Talks** | Engineering & research exposure |

## Learn → Practice → Compete → Build → Lead → Teach

We aim to create a continuous learning loop: build foundations, practice consistently, compete in real challenges, ship projects, lead initiatives, and give knowledge back through teaching and mentorship.

## GitHub Organization

This organization is the chapter's long-term engineering workspace for:

- Official website infrastructure
- Event and contest platforms
- Learning repositories
- Developer tools and utilities
- Campus/community applications
- Open-source projects
- Technical experiments
- Historical archives

### Engineering Principles

**Build in public.** Make projects discoverable whenever appropriate.

**Prefer maintainability.** Favor readable code, sensible architecture, and good documentation.

**Teach through repositories.** Projects should be understandable and runnable by future contributors.

**Document decisions.** Record important architecture, deployment, and operational choices.

**Protect secrets.** Never commit passwords, database credentials, OAuth secrets, API keys, tokens, private keys, or production environment files.

## Contribution Workflow

```text
Idea / Issue
    ↓
Discuss Scope
    ↓
Create Branch
    ↓
Implement
    ↓
Test
    ↓
Pull Request
    ↓
Review
    ↓
Merge
    ↓
Document
```

Before opening a PR, read the repository documentation, keep changes focused, run tests and checks, update docs when necessary, and never commit secrets.

Example commit styles:

```text
feat: add event registration flow
fix: prevent duplicate submissions
docs: improve contributor setup
refactor: simplify authorization
test: add permission regression tests
chore: update dependencies
security: remove exposed credential fallback
```

## Official Website

Repository: https://github.com/acm-bitmesra/acm-bitmesra.github.io

The current production website uses **Next.js 15, TypeScript, Tailwind CSS, PostgreSQL/Neon, Drizzle ORM, Better Auth, Google OAuth, and Cloudflare Workers via OpenNext**.

The platform includes public chapter information, events, resources, team and alumni records, a database-backed editorial platform, and a protected admin console.

## Authentication & Administration

The website separates authentication from authorization:

```text
Google Identity
      ↓
Better Auth Session
      ↓
ACM Chapter Member
      ↓
Organizational Role
      ↓
Permission
      ↓
Admin Action
```

The authorization layer includes organizational roles such as President, Vice President, General Secretary, Joint Secretary, Technical Head, Content Head, Authorized Editor, SIG Lead, and Chapter Member.

Administrative actions are intended to be server-authorized and auditable.

## Editorial & Digital Archive

The website supports structured editorial content with drafts, review, publication, revisions, slug history, tags, multiple authors, historical author-role snapshots, and audit logging.

The wider platform preserves events, workshops, contests, hackathons, technical talks, team history, alumni information, and chapter archives.

## Yearly Handover

ACM BIT Mesra is a continuing student organization. Leadership changes should create a new academic term while preserving historical leadership, authorship, event ownership, and audit records.

A handover is a transition—not a database reset.

## Accessibility & Performance

Chapter software should prioritize keyboard accessibility, semantic HTML, readable contrast, responsive/mobile-first layouts, touch-friendly controls, meaningful loading/error states, efficient queries, pagination, optimized media, and stable performance on mobile networks.

## Accuracy

Leadership, dates, event rules, sponsorships, statistics, and other time-sensitive information can change. Verify current information against the official chapter website, relevant repository data, and institutional sources before publishing.

---

<p align="center">
  <strong>ACM BIT Mesra</strong><br/>
  <em>Build. Compete. Create.</em>
</p>
