<div align="center">

<img src="./logo-squircle.png" alt="Sriram G S Logo" width="96" height="96" />

# Sriram G S

**Software Developer & Competitive Programmer**

[gssriram.live](https://gssriram.live) &nbsp;·&nbsp; [gssriram.is-a.dev](https://gssriram.is-a.dev)

[![Live Site](https://img.shields.io/badge/Live_Site-gssriram.live-2383E2?style=for-the-badge&labelColor=191919&logo=cloudflare&logoColor=F38020)](https://gssriram.live)
[![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-Contact_API-222222?style=for-the-badge&labelColor=191919&logo=cloudflareworkers&logoColor=F38020)](https://gssriram.live/contact)
[![Stack](https://img.shields.io/badge/Stack-HTML5_·_CSS3_·_JS-222222?style=for-the-badge&labelColor=191919&logo=javascript&logoColor=F7DF1E)](https://gssriram.live/skills)
[![Portfolio](https://img.shields.io/badge/Portfolio-Personal_Showcase-222222?style=for-the-badge&labelColor=191919&logo=github&logoColor=ECECEC)](https://github.com/gssriram9050/gssriram)

</div>

---

## 🧭 Overview

A fast, zero-build static single-page portfolio designed around a minimal `#191919` dark editorial canvas with clean slash-based routing across ten views. It pairs structured JSON-LD SEO metadata (`ProfilePage`, `Person`, and `WebSite`) with an origin-locked Cloudflare Workers contact relay backed by Google Apps Script.

## 🗺️ Routes (10 Pages)

| # | Route | Section | Overview |
|---:|---|---|---|
| 1 | [`/`](https://gssriram.live/) | **About Me** | Hero summary, current roles, and resume access |
| 2 | [`/education`](https://gssriram.live/education) | **Education** | Academic qualifications, CGPA, scholarships, and schooling |
| 3 | [`/skills`](https://gssriram.live/skills) | **Skills** | Grouped technical capabilities with inline SVG logo-backed badges |
| 4 | [`/research`](https://gssriram.live/research) | **Research** | Published and applied research work with repository and live links |
| 5 | [`/projects`](https://gssriram.live/projects) | **Projects** | Full-stack, algorithmic, and embedded systems builds |
| 6 | [`/experience`](https://gssriram.live/experience) | **Experience** | Internships, open-source contributions, and campus leadership |
| 7 | [`/profiles`](https://gssriram.live/profiles) | **Profiles** | Searchable and filterable coding, engineering, and community hubs |
| 8 | [`/achievements`](https://gssriram.live/achievements) | **Achievements** | Competitive programming rankings, hackathons, and awards |
| 9 | [`/certificates`](https://gssriram.live/certificates) | **Certificates** | Tier-filtered credentials with search and verification modal |
| 10 | [`/contact`](https://gssriram.live/contact) | **Contact** | Direct email, resume preview, and Worker-backed message form |

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| **Frontend** | ![HTML5](https://img.shields.io/badge/HTML5-222222?style=flat-square&labelColor=191919&logo=html5&logoColor=E34F26) ![CSS3](https://img.shields.io/badge/CSS3-222222?style=flat-square&labelColor=191919&logo=css&logoColor=2684FF) ![Vanilla JavaScript](https://img.shields.io/badge/Vanilla_JavaScript-222222?style=flat-square&labelColor=191919&logo=javascript&logoColor=F7DF1E) ![Inline SVGs](https://img.shields.io/badge/Inline_SVGs-222222?style=flat-square&labelColor=191919&logo=svg&logoColor=FFB13B) |
| **Hosting & Backend** | ![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-222222?style=flat-square&labelColor=191919&logo=cloudflareworkers&logoColor=F38020) ![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-Static_Assets-222222?style=flat-square&labelColor=191919&logo=cloudflarepages&logoColor=F38020) ![Google Apps Script](https://img.shields.io/badge/Google_Apps_Script-222222?style=flat-square&labelColor=191919&logo=googleappsscript&logoColor=4285F4) |
| **SEO & Standards** | ![JSON-LD Schema](https://img.shields.io/badge/JSON--LD_Schema-222222?style=flat-square&labelColor=191919&logo=json&logoColor=ECECEC) ![Open Graph](https://img.shields.io/badge/Open_Graph-222222?style=flat-square&labelColor=191919&logo=opengraph&logoColor=5AA9F2) ![Twitter Cards](https://img.shields.io/badge/Twitter_Cards-222222?style=flat-square&labelColor=191919&logo=x&logoColor=ECECEC) ![Sitemap XML](https://img.shields.io/badge/Sitemap_XML-222222?style=flat-square&labelColor=191919&logo=googlesearchconsole&logoColor=4285F4) ![robots.txt](https://img.shields.io/badge/robots.txt-222222?style=flat-square&labelColor=191919&logo=w3c&logoColor=5AA9F2) ![_redirects](https://img.shields.io/badge/_redirects-222222?style=flat-square&labelColor=191919&logo=cloudflare&logoColor=F38020) |

## ✨ Key Features

- **Clean Slash-URL SPA Routing** — Client-side History API router serving all 10 views from a single document, backed by `_redirects` rules and legacy hash support.
- **Minimal `#191919` Dark Design** — High-contrast editorial typography (`Inter`) on `#191919` / `#202020` surfaces with hairline dividers and muted borders.
- **Inline SVG Skill Pills** — Zero-dependency, instant-loading SVG badges grouped cleanly across languages, frameworks, databases, cloud, and tools on `/skills`.
- **Custom `404.html` Fallback** — Matching dark error page with an automatic timed redirect back to `/`.
- **Dynamic Per-Route Metadata** — Updates `<title>` and `<link rel="canonical">` (`https://gssriram.live/...`) on every route transition alongside `ProfilePage`, `Person`, and `WebSite` JSON-LD.
- **Origin-Locked Contact API** — Client-side validation and plain-text status feedback wired to a Cloudflare Worker with CORS origin enforcement, Apps Script delivery, and automatic `mailto:` fallback.

## 📁 Repository Structure

```text
gssriram/
├── index.html          # Single-document SPA (views, styles, inline SVGs, router, contact client)
├── 404.html            # Matching dark 404 fallback page with timed redirect
├── _redirects          # Clean-route rewrite rules and /about -> / redirect
├── sitemap.xml         # Canonical XML index of all 10 routes
├── robots.txt          # Search crawler directives and sitemap location
├── llms.txt            # Plain-text structured site summary
├── profile.png         # Portfolio profile image
├── logo-squircle.png   # Squircle-masked README header logo
├── favicon.png         # Site favicon
├── resume.pdf          # Downloadable PDF resume
└── README.md           # Project documentation
```

## 🔄 Workflow

```text
Development & Deployment
------------------------
Edit index.html / assets
        │
        ▼
Git Commit & Push (main)
        │
        ▼
Cloudflare Workers Builds
        │
        ▼
Live on https://gssriram.live


Contact Form Flow
-----------------
Browser (/contact)
        │
        ▼  POST
contact-form Worker (Origin CORS + Validation)
        │
        ▼  Server-side Relay
Google Apps Script Relay
        │
        ▼
Inbox (Owner Notification + Sender Auto-Reply)
```

## 🔗 Links & Credits

- **Primary Portfolio** — [https://gssriram.live](https://gssriram.live)
- **Alternate Mirror** — [https://gssriram.is-a.dev](https://gssriram.is-a.dev)
- **GitHub** — [https://github.com/gssriram9050](https://github.com/gssriram9050)

---

<div align="center">

© Sriram G S · 2026

</div>
