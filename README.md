<div align="center">

# 🎓 AI Literacy Games

### A free, open-source set of AI-literacy games for the whole K–12 school community — students, teachers, and parents.

[![License: MIT](https://img.shields.io/badge/License-MIT-FFD23F.svg)](./LICENSE)
[![Made with HTML](https://img.shields.io/badge/built%20with-HTML%20%2B%20vanilla%20JS-41E9FF.svg)](#tech)
[![No build step](https://img.shields.io/badge/setup-no%20build%20·%20no%20server-7CF95C.svg)](#-getting-started-deploy-in-10-minutes)
[![Privacy](https://img.shields.io/badge/privacy-no%20accounts%20·%20no%20tracking-FF9EC4.svg)](#-privacy-by-design)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-8C6BFF.svg)](#-contributing)

**[▶ Live Demo](https://dl508.github.io/k12-ai-literacy-games/)** · **[🚀 Students](https://dl508.github.io/k12-ai-literacy-games/ai-quest-academy.html)** · **[🏛️ Teachers](https://dl508.github.io/k12-ai-literacy-games/the-socratic-staffroom.html)** · **[☕ Parents](https://dl508.github.io/k12-ai-literacy-games/the-ai-talk.html)**

<img src="screenshots/landing.svg" alt="The AI Literacy Games menu: three cards for students, teachers, and parents" width="100%">

</div>

---

## 📖 About This Project

**AI Literacy Games** is a collection of three playful, browser-based games that teach AI literacy to the three groups who shape how a child meets artificial intelligence: the **student** who uses it, the **teacher** who guides it, and the **parent** who talks about it at home.

Each game is a single self-contained HTML file. There is **no build step, no server, no database, and no sign-up**. Everything — the artwork, the sounds, the questions, the scoring — lives in one file that you can open by double-clicking it or host anywhere static files are served. A child's name and progress are saved only in their own browser and are never transmitted anywhere.

The project is **free forever and open source under the MIT license**, so any school, district, library, or parent group can use it, translate it, remix it for their own subjects, or host their own copy at no cost.

> **Why I built this.** AI arrived in classrooms faster than guidance did. Most "AI for schools" material is a policy PDF or a webinar — something you read once and forget. Kids don't need another lecture about AI; they need to *practice the thinking*. And they can't do it alone: a student's habits are shaped by what their teacher asks and what their parent says at dinner. So instead of one tool for one audience, this is one small, joyful, privacy-respecting toolkit for the whole community around the child — built so a busy teacher or parent can hand it out in a single link, for free. — **David Lee**

---

## 🎮 The Three Editions

### 🚀 AI Quest Academy — for Students (K–12)
A bright arcade where learners train a robot mascot, bust bias, guard their privacy, and climb from Cadet to AI Champion.

<img src="screenshots/students.svg" alt="AI Quest Academy gameplay screenshot" width="100%">

- **5 mini-games:** Robot Trainer (machine learning), AI Spotter (real vs. AI), Bias Buster, Privacy Guardian, Brain Boss (vocabulary)
- **4 grade bands** — every one of 128 questions is rewritten for K‑2, 3‑5, 6‑8, and 9‑12
- Synthesized sound effects, confetti, XP & levels, 10 collectible badges, and a printable certificate

### 🏛️ The Socratic Staffroom — for Teachers (every subject)
A chalkboard seminar that trains the core teaching move of the AI age: meeting a student's AI claim with the **right next question** instead of a lecture or a ban.

<img src="screenshots/teachers.svg" alt="The Socratic Staffroom gameplay screenshot" width="100%">

- **48 real classroom scenarios** across English, History, Math, Foreign Languages, Sports & PE, Music, Science, and the Humanities
- Built on the **Socratic method** — six question types (clarify, assumptions, evidence, viewpoints, implications, and questioning the question) grow a collectible **Laurel Wreath**
- Each completed subject unlocks a ready-to-use **seminar opener** for class tomorrow

### ☕ The AI Talk — for Parents
A warm kitchen-table game for the AI questions kids bring home, ending in a printable deck of conversation starters.

<img src="screenshots/parents.svg" alt="The AI Talk gameplay screenshot" width="100%">

- **5 missions:** Myth Meltdown, Kid Says…, Scam Shield, Privacy Patrol, Jargon Buster
- A collectible, **printable deck of 15 dinner-table conversation cards**
- Warm synthesized sounds, badges, parent levels, and a certificate

➡️ **See the full illustrated walkthrough in [`demo.html`](./demo.html)** (or [view it live](https://dl508.github.io/k12-ai-literacy-games/demo.html)).

---

## 🏫 Why for a K–12 School Environment?

AI literacy is quickly becoming a core skill, like reading a map or crossing the street — and it isn't only for the tech-inclined kid. These games are designed for a school setting specifically:

- **The whole community, not just the classroom.** Students, teachers, and parents each get their own game, so the same ideas get reinforced in class *and* at home.
- **Every subject, not just computer lab.** The teacher edition brings AI literacy into English, History, Math, Music, PE, and more — because that's where students actually meet AI.
- **Safe to deploy at scale.** No accounts, no data collection, and no ads means it clears the privacy bar that school tools must meet, and a teacher can share it in one link.
- **Pedagogy over panic.** The approach is curiosity and critical thinking — the Socratic method, "productive discomfort," and real conversation — not fear or prohibition.
- **Free and forkable.** Under MIT, any school can translate it, adapt scenarios to local context, or host its own copy forever at zero cost.

---

## 🔒 Privacy by Design

- **No accounts and no sign-up.** Players just open a link.
- **No data leaves the device.** A player's name and progress are stored only in their own browser (`localStorage`).
- **No third-party trackers, analytics, or ads.**
- **No network calls** except loading Google Fonts for display.

This makes the games straightforward from a COPPA/FERPA standpoint — but always follow your own district's review process before rolling out any tool.

---

## 🚀 Getting Started (deploy in ~10 minutes)

These are plain HTML files, so hosting is easy and free. **The recommended path is GitHub Pages** — no code, no server.

1. **Fork or download** this repository.
2. Push the files to a **public** repository of your own.
3. Go to **Settings → Pages → Build and deployment**, set **Source: Deploy from a branch**, choose branch **`main`** / folder **`/ (root)`**, and **Save**.
4. Wait ~2 minutes. Your games are live at `https://YOUR-USERNAME.github.io/YOUR-REPO/`.

A complete, click-by-click guide written for people with **no GitHub experience** is included:
**[`GitHub-Repo-Setup-Guide.md`](./GitHub-Repo-Setup-Guide.md)**.

> **Prefer to just try it?** Download the repo and double-click any `.html` file — the games run offline, straight from your computer.

### Other free hosting options
Any static host works: Netlify, Cloudflare Pages, Google Cloud Storage, or your school's own web server. Just upload the files.

---

## 🗂️ What's in this repository

| File | What it is |
|---|---|
| `index.html` | The welcome menu linking all three games |
| `ai-quest-academy.html` | 🚀 Students game |
| `the-socratic-staffroom.html` | 🏛️ Teachers game |
| `the-ai-talk.html` | ☕ Parents game |
| `demo.html` | Illustrated walkthrough / gallery page |
| `screenshots/` | Preview images used in this README and the demo |
| `LICENSE` | MIT license |
| `CONTRIBUTING.md` | How to contribute (beginner-friendly) |
| `.github/ISSUE_TEMPLATE/` | Bug, content, and translation issue forms |
| `GitHub-Repo-Setup-Guide.md` | Step-by-step setup for GitHub beginners |

---

## 🧩 Tech

No frameworks, no build tooling, no dependencies to install. Each game is one HTML file containing:

- **Vanilla JavaScript** for all game logic and state
- **Web Audio API** for sound effects synthesized in the browser (no audio files)
- **Inline SVG** for the animated mascots and the laurel wreath
- **`localStorage`** for saving progress on-device
- **Google Fonts** for typography

This is deliberate: a single portable file with zero dependencies will still open and run years from now, and anyone can read or edit it without a developer toolchain.

---

## 🙌 Contributing

Contributions are welcome — especially **translations**, **new subject scenarios** for the teacher edition, and **accessibility improvements**. Because each game is a single file with readable content arrays near the top of its `<script>`, editing questions is approachable even if you're not a programmer.

- 📋 Read the short **[Contributing Guide](./CONTRIBUTING.md)** first — it shows where the content lives and how to edit from the browser, no command line needed.
- 🐛 Found a bug, have a content idea, or want to translate a game? **[Open an issue](../../issues/new/choose)** and pick a template (bug report · content suggestion · translation offer).

Every game must stay a single dependency-free HTML file with no tracking or external calls — that's what keeps it portable and safe for schools.

---

## 📜 License

Released under the **[MIT License](./LICENSE)** — free to use, modify, and distribute, including in schools and commercial settings, with attribution. Copyright © 2026 **David Lee**.

---

<div align="center">

**Made by David Lee** · for the K–12 school community · free &amp; open source 💛

</div>
