<div align="center">

# Sriram G S

**Software Developer & Competitive Programmer**<br>
B.Tech Information Technology · Karpagam College of Engineering

[![Primary](https://img.shields.io/badge/Primary-gssriram.live-191919?style=for-the-badge)](https://gssriram.live)
[![Alternate](https://img.shields.io/badge/Alternate-gssriram.is--a.dev-191919?style=for-the-badge)](https://gssriram.is-a.dev)

![HTML5](https://img.shields.io/badge/HTML5-191919?style=flat-square&logo=html5)
![CSS3](https://img.shields.io/badge/CSS3-191919?style=flat-square&logo=css)
![JavaScript](https://img.shields.io/badge/JavaScript-191919?style=flat-square&logo=javascript)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-191919?style=flat-square&logo=cloudflarepages)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-191919?style=flat-square&logo=cloudflareworkers)
![Apps Script](https://img.shields.io/badge/Apps_Script-191919?style=flat-square&logo=googleappsscript)

</div>

> [!NOTE]
> This repository is a **showcase and architecture overview** of my personal portfolio. It is not a reusable starter template or a setup guide for others.

---

## Overview

A dark, editorial portfolio on a `#191919` canvas, set in Inter. Built with hand-authored HTML, CSS, and vanilla JavaScript — zero frameworks, zero build step, and static edge delivery on Cloudflare Pages.

| Portfolio | Role | URL |
|---|---|---|
| **Primary** | Canonical personal portfolio & domain | [https://gssriram.live](https://gssriram.live) |
| **Alternate** | Developer mirror portfolio | [https://gssriram.is-a.dev](https://gssriram.is-a.dev) |

## Routes

One document, nine clean URLs. A client-side router swaps views and updates `document.title` and `<link rel="canonical">` dynamically.

| Route | View |
|---|---|
| `/` | Home & summary |
| `/education` | Education |
| `/research` | Research |
| `/projects` | Projects |
| `/experience` | Experience & leadership |
| `/profiles` | Coding, engineering & community profiles (with search & category filters) |
| `/achievements` | Achievements |
| `/certificates` | Certifications (with search, tier filters & verification modal) |
| `/contact` | Contact details & message form |

`_redirects` serves every clean route on Cloudflare Pages and permanently redirects `/about` to `/`. Unknown paths fall back to a matching dark `404.html` that redirects visitors home.

## Architecture

```mermaid
flowchart LR
    V([Visitor]) --> P[Cloudflare Pages<br/>static site]
    P -->|HTTPS POST| W[Cloudflare Worker<br/>origin check & validation]
    W -->|server-side relay| A[Google Apps Script<br/>mail relay]
    A --> O([Owner alert])
    A --> R([Auto-reply to sender])
    P -.->|fallback| M([Visitor's mail app via mailto:])
```

## Contact Pipeline

| Layer | Responsibility |
|---|---|
| **Frontend** | Client-side validation, sending/status feedback rendered strictly as plain text, and automatic `mailto:` fallback if delivery fails |
| **Cloudflare Worker** | Validates origin, handles CORS preflight, enforces field limits and email format, and forwards submissions server-side |
| **Apps Script** | Delivers owner notifications and sender auto-replies while preserving email threading |

All relay credentials and backend secrets remain strictly server-side and are never shipped to the client or committed to this repository.

## SEO & Discoverability

- Canonical primary URL (`https://gssriram.live`) across `<link rel="canonical">`, Open Graph, and Twitter Card metadata
- Structured data (`WebSite`, `ProfilePage`, and `Person`) in JSON-LD
- `robots.txt`, `sitemap.xml`, and `llms.txt` for search engines and AI crawlers
- Google Search Console and Zoho domain ownership verification preserved

## Repository Structure

```text
.
├── index.html                      # Single-document app (views, styles, router, contact client)
├── 404.html                        # Dark fallback page
├── _redirects                      # Cloudflare Pages clean-route rules
├── robots.txt                      # Crawler rules & sitemap pointer
├── sitemap.xml                     # Canonical route index
├── llms.txt                        # AI-readable portfolio summary
├── zoho-domain-verification.html   # Domain mail verification
├── profile.png                     # Profile avatar
├── favicon.png                     # Site icon
├── resume.pdf                      # Printable resume
└── README.md                       # Architecture showcase
```

---

<div align="center">

[Primary (`gssriram.live`)](https://gssriram.live) · [Alternate (`gssriram.is-a.dev`)](https://gssriram.is-a.dev) · [GitHub](https://github.com/gssriram9050) · [LinkedIn](https://linkedin.com/in/gssriramofficial) · [Codolio](https://codolio.com/profile/gssriram)

© Sriram G S

</div>
