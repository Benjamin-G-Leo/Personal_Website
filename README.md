<div align="center">

<img src="docs/icon.svg" width="88" alt="A spider hanging from a web">

# Ben Gary Leo: Portfolio

**A Spider-Man themed portfolio. Scroll down,<br>and a web thread pulls each project into view.**

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88CE02?logo=greensock&logoColor=white)
![Vercel](https://img.shields.io/badge/Hosted_on-Vercel-000000?logo=vercel&logoColor=white)

[**Visit the site**](https://personal-website-ben-c6ea.vercel.app) · [**What's on it**](#whats-on-it) · [**How it works**](#how-it-works) · [**Edit the content**](#edit-the-content) · [**Run it**](#run-it)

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

## How it works

```mermaid
flowchart LR
  J["JSON files<br/>projects, about, profile"] --> N["Next.js<br/>builds static pages"]
  N --> B["Your browser"]
  B --> L["Intro"]
  L -->|"signals it's done"| H["Hero animates"]
  SC["Scrolling<br/>(Lenis)"] --> ST["ScrollTrigger"]
  ST --> P["Thread draws,<br/>cards swing in"]
```

**Content and design are separate.** Components read their text from JSON, so adding a project card means adding one entry.

**The page opens in order.** The intro draws a portrait from dots, then signals that it's leaving. The hero waits for that
signal, with a timer as a safety net, before its web draws itself.

**Scrolling drives the story.** Lenis smooths the scroll. ScrollTrigger turns scroll position into animation progress, so the
thread grows as you move down and shrinks as you go back up.

**Nothing loads from elsewhere.** The pages are static, and the security policy blocks scripts, styles and fonts from other sites.

## Edit the content

The words live in JSON, so most updates never touch a component.

| File | Controls |
|---|---|
| [`data/projects.json`](data/projects.json) | Domains, project cards, skill tags, and `repo`, `live` and `video` links. Leave out `repo` for a private project. |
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

## Why these tools

| Technology | What it does here | Why it fits |
|---|---|---|
| **Next.js 16** | Builds and serves the site | Produces static pages that load fast and are easy for search engines to read |
| **React 19** | Splits the page into sections | Each section keeps its own markup, styles and animation |
| **TypeScript** | The code itself | Catches a mistyped field before the site is published |
| **GSAP + ScrollTrigger** | Every animation | Precise timelines that can be tied to scrolling, which plain CSS struggles with |
| **Lenis** | Smooth scrolling | Even scroll movement keeps the thread animation smooth |
| **CSS Modules** | Styling | Styles for one section can't leak into another |
| **Vercel** | Hosting | Every push to `main` publishes the site |

## What each file does

| File | What it does |
|---|---|
| [`page.tsx`](app/page.tsx) | Puts the sections in order |
| [`layout.tsx`](app/layout.tsx), [`globals.css`](app/globals.css) | Fonts, page details and shared styles |
| [`Loader.tsx`](components/Loader.tsx) | The intro: a portrait assembled from dots, then a web |
| [`Hero.tsx`](components/Hero.tsx) | The title, web lines and hanging spider |
| [`About.tsx`](components/About.tsx) | Bio, education, skills and certifications |
| [`Projects.tsx`](components/Projects.tsx) | The scroll-drawn thread, domains and project cards |
| [`Contact.tsx`](components/Contact.tsx) | Contact links |
| [`Nav.tsx`](components/Nav.tsx) | The sticky menu, its drop-downs and the active section |
| [`Background.tsx`](components/Background.tsx) | Section glows and corner webs |
| [`Cursor.tsx`](components/Cursor.tsx) | The custom cursor |
| [`SmoothScroll.tsx`](components/SmoothScroll.tsx) | Connects Lenis to the animations |
| [`projects.json`](data/projects.json), [`about.json`](data/about.json), [`profile.json`](data/profile.json) | All the content |
| [`portrait.json`](data/portrait.json) | The dots that make up the intro portrait |
| [`next.config.ts`](next.config.ts) | Security headers |
| [`GRAPH_REPORT.md`](graphify-out/GRAPH_REPORT.md) | A map of the code, made with graphify |

Each component has a matching `.module.css` file for its styles.

## Next ideas

- [ ] Project screenshots on the cards
- [ ] Resume download
- [ ] Custom domain

## License

**All rights reserved.** You're welcome to read the code, but you may not copy, reuse, modify or deploy it without written
permission. See [LICENSE](LICENSE).

---

<sub>A personal fan-themed project, not affiliated with Marvel or Sony.</sub>
