# Making It Up — Daily AI Quiz

**A Creative Konsoles project.**

Single-file browser quiz that keeps you sharp on the AI industry — companies, models, people, products, concepts, and the business layer underneath it all. 101 questions across 6 categories. Every attempt draws a fresh random 10.

---

## What it does

- **101 questions** across 6 categories: Companies · Models · People · Industry · Products · Concepts
- **Random selection** every attempt — no two quizzes are the same
- **Streak tracking** — saved in localStorage, persists across sessions
- **Answer explanations** after every question — actually learn something
- **Zero dependencies** — one `.html` file, runs offline, no server needed

---

## Run it

Open `index.html` in any browser. That's it.

```bash
open index.html
```

Or serve it locally for a cleaner experience:

```bash
python3 -m http.server 8080
# then open localhost:8080
```

---

## Stack

| Layer | Tech |
|---|---|
| Structure | Vanilla HTML/CSS/JS — single file |
| Fonts | Space Grotesk · Inter · JetBrains Mono (Google Fonts) |
| Storage | localStorage (streak + scores) |
| Hosting | GitHub Pages ready |

---

## Deploy to GitHub Pages

1. Push this repo to GitHub (already done if you're reading this)
2. Settings → Pages → Source: `main` branch → Save
3. Your quiz lives at `https://papjamzzz.github.io/making-it-up`

---

## Question categories

| Category | Focus |
|---|---|
| **Companies** | Labs, investors, chip makers, tools |
| **Models** | Architecture, benchmarks, techniques |
| **People** | Founders, researchers, executives |
| **Industry** | Regulations, economics, infrastructure |
| **Products** | Apps, APIs, platforms |
| **Concepts** | Prompting, training, safety, alignment |

---

## Part of the CK stack

| Project | What it does |
|---|---|
| [5i](https://github.com/papjamzzz/5i) | One prompt through 5 AI models simultaneously |
| [Pipeline](https://github.com/papjamzzz/pipeline) | Project tracker + terminal dashboard |
| [KodeKeeper](https://github.com/papjamzzz/kodekeeper) | Claude Code terminal statusline |
| [Launcher](https://github.com/papjamzzz/launcher) | Control hub for all CK tools |
| **Making It Up** | Daily AI quiz — you are here |

---

Built with Claude · [creativekonsoles.com](https://creativekonsoles.com)
