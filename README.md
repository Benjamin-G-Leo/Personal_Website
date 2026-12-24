<div align="center">

# Ben Gary Leo: Portfolio

**A Spider-Man themed portfolio. Scroll down,<br>and a web thread pulls each project into view.**

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88CE02?logo=greensock&logoColor=white)
![Vercel](https://img.shields.io/badge/Hosted_on-Vercel-000000?logo=vercel&logoColor=white)

[**Visit the site**](https://personal-website-ben-c6ea.vercel.app) · [**What's on it**](#whats-on-it) · [**Edit the content**](#edit-the-content) · [**Run it**](#run-it)

<a href="https://personal-website-ben-c6ea.vercel.app"><img src="docs/screenshots/hero.jpg" width="820" alt="Hero section: a spider hanging from a thread above the name Ben Gary Leo"></a>

</div>

---

## What's on it

| Section | What it does |
|---|---|
| **Hero** | Web lines draw themselves, and a spider hangs on a thread that stretches as you scroll. |
| **About** | The "origin story": bio, education, leadership, skills and certifications. |
| **Projects** | Four domains joined by one web thread. Cards swing in, with links to the code and live demos. |
| **Contact** | GitHub, LinkedIn and email. |

![Projects section with cards grouped under AI and Data Systems](docs/screenshots/projects.jpg)

**Motion is optional.** Animations respect `prefers-reduced-motion`, and the layout has been checked at phone (375px) and
desktop widths.

## Edit the content

The words live in JSON, so most updates never touch a component.

| File | Controls |
|---|---|
| [`data/projects.json`](data/projects.json) | Domains, project cards, skill tags, and repo and demo links. Leave out `repo` for a private project. |
| [`data/about.json`](data/about.json) | Bio, education, skills, leadership and certifications |
| [`data/profile.json`](data/profile.json) | Name and contact links |

## Run it

You need Node.js 20.9 or later.

```bash
git clone https://github.com/Benjamin-G-Leo/Personal_Website.git
cd Personal_Website
npm install
npm run dev
```

Open http://localhost:3000. Also available: `npm run build` and `npm run lint`.

## Built with

| Area | Technology |
|---|---|
| **Framework** | Next.js 16 (App Router), React 19, TypeScript |
| **Motion** | GSAP with ScrollTrigger, Lenis smooth scrolling |
| **Styling** | One CSS module per component |
| **Security** | Content Security Policy and other headers, set in [`next.config.ts`](next.config.ts) |
| **Hosting** | Vercel; every push to `main` deploys |

## Explore the code

| Path | What's there |
|---|---|
| [`app/`](app) | Layout, global styles and the home page |
| [`components/`](components) | Each section, plus the loader, cursor, background and smooth scrolling |
| [`data/`](data) | All the content |
| [`graphify-out/`](graphify-out/GRAPH_REPORT.md) | A map of the code, made with [graphify](https://github.com/safishamsi/graphify). Download `graph.html` to explore it. |

## Next ideas

- [ ] Project screenshots on the cards
- [ ] Resume download
- [ ] Custom domain

---

<sub>A personal fan-themed project, not affiliated with Marvel or Sony.</sub>
