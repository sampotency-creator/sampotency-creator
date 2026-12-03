<!--
  GitHub profile README for github.com/sampotency-creator
  Rendered from the repository sampotency-creator/sampotency-creator.
  Banners live in assets/. Statistics cards are generated from public GitHub data.
  To add a project, copy one block in FEATURED PROJECTS and edit it.
-->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.jpg">
  <img src="assets/banner-light.jpg" alt="Sampotency Okoh, AI engineer in development and Python developer" width="100%">
</picture>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1400&color=3B82F6&center=true&vCenter=true&width=760&lines=Building+small+Python+systems+that+solve+real+problems%3BLearning+AI+engineering+one+project+at+a+time" alt="Building small Python systems that solve real problems. Learning AI engineering one project at a time." width="760">

**AI Engineer in Development · Python Developer**

Emerging AI engineer and Python developer based in Nigeria. I learn by building:
every concept I study becomes a working program, committed with the reasoning behind it.

<a href="https://www.linkedin.com/in/sampotency-okoh-034468226"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="Sampotency Okoh on LinkedIn" height="30"></a>
<a href="https://github.com/sampotency-creator"><img src="https://img.shields.io/badge/GitHub-sampotency--creator-1F2937?style=for-the-badge" alt="sampotency-creator on GitHub" height="30"></a>
<a href="https://sampotency-portfolio.onrender.com"><img src="https://img.shields.io/badge/Portfolio-Live-2563EB?style=for-the-badge" alt="Sampotency Okoh's live portfolio site" height="30"></a>
<a href="mailto:sampotency@gmail.com"><img src="https://img.shields.io/badge/Email-sampotency%40gmail.com-334155?style=for-the-badge" alt="Email Sampotency Okoh" height="30"></a>

<sub>Open to AI engineering and Python development internships, fellowships and entry-level roles.</sub>

</div>

---

## About

I came into software after four years in a classroom in Benue State, Nigeria (2019 to 2023). Explaining a difficult idea to thirty students is still how I learn best: if I cannot describe a system plainly, I do not understand it yet.

Today I build with Python. My repositories are deliberately small and finished. A campus IT helpdesk with a real ticket workflow and an SLA queue. A JSON-backed ticket store. A first AI integration that calls a hosted model through an OpenAI-compatible API. None of them are impressive at scale, and that is the point: each one was built to answer a specific question about how software behaves under pressure.

I am part of the Learn2Earn Fellowship, where I study Python, object-oriented design, data structures and algorithms, NumPy, REST APIs, Git and Linux. My direction is AI engineering: connecting models to practical tools that do real work, with clean structure and honest limits.

## Current Focus

| Area | What that looks like right now |
| --- | --- |
| **Python engineering** | Writing Python most days: modules, packages, command-line tools, and `unittest` suites that exercise the edge cases. |
| **AI engineering foundations** | How language models actually behave: tokens, context, prompting, model APIs, and how to judge whether an answer is any good. |
| **API integration** | Wiring Python to external services: the OpenAI SDK against a hosted endpoint, REST calls, JSON payloads, and keys kept in environment variables. |
| **Data structures and algorithms** | Practising decomposition and complexity, and choosing a structure deliberately before writing code. |
| **Backend engineering** | Modelling state, validation and workflows in plain Python: ticket lifecycles, duplicate detection, SLA rules. |
| **LLM application development** | Building small tools that call a model and do something useful with the response, instead of stopping at a chat window. |
| **Automation** | Replacing manual steps with scripts: parsing input, persisting to disk, sorting work by what actually needs attention. |
| **Intelligent systems** | Reading about retrieval-augmented generation and agent patterns. Exploring, not shipped. |

## Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,git,github,linux,bash,vscode,html,css,js&theme=dark&perline=9" alt="Python, Git, GitHub, Linux, Bash, VS Code, HTML, CSS and JavaScript" width="420">

</div>

**Used in my repositories**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge)
![unittest](https://img.shields.io/badge/unittest-tested-0F766E?style=for-the-badge)
![JSON](https://img.shields.io/badge/JSON-292929?style=for-the-badge)
![REST APIs](https://img.shields.io/badge/REST_APIs-integration-0B7285?style=for-the-badge)
![OpenAI SDK](https://img.shields.io/badge/OpenAI_SDK-412991?style=for-the-badge)
![Groq](https://img.shields.io/badge/Groq_API-F55036?style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge)
![Render](https://img.shields.io/badge/Render-deployed-000000?style=for-the-badge)

**Daily tools**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge)
![Codespaces](https://img.shields.io/badge/Codespaces-24292E?style=for-the-badge)

**Currently learning**

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square)

Data structures and algorithms, object-oriented design, and retrieval basics are studied alongside these, mostly in notebooks and small scripts.

**Exploring next:** the OpenAI API beyond the Groq-compatible endpoint, retrieval-augmented generation with a vector store, tool calling and agent patterns, and backend frameworks for serving Python services.

## Featured Projects

### CampusFlow

**A command-line IT helpdesk for a campus support desk.** Team repository for the AI-Native Engineering Sprint.

> **The problem:** support requests were tracked in conversation and memory. No shared queue, no agreed priority, and no way to see which ticket was about to breach its service window.

**What it does**

- Creates, assigns and moves tickets through `open` → `in_progress` → `resolved`
- Warns about a likely duplicate before a second ticket is filed for the same issue
- Sorts the work queue by priority so the desk knows what to pick up next
- Runs an SLA queue that surfaces overdue and due-soon tickets with health metrics
- Records an event history, with an atomicity test that keeps state consistent
- Includes a knowledge lab quiz for first-line troubleshooting

**SLA rules in the implementation**

| Priority | Service window | Due-soon warning |
| --- | --- | --- |
| Critical | 1 hour | within 240 minutes |
| High | 4 hours | within 240 minutes |
| Medium | 24 hours | within 240 minutes |
| Low | 48 hours | within 240 minutes |

![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square)
![unittest](https://img.shields.io/badge/unittest-0F766E?style=flat-square)
![JSON](https://img.shields.io/badge/JSON-292929?style=flat-square)
![CLI](https://img.shields.io/badge/CLI-1F2937?style=flat-square)

<a href="https://github.com/sampotency-creator/campusflow-team-sampotency-ikwuje"><img src="https://img.shields.io/badge/View_Repository-2563EB?style=for-the-badge" alt="Open the CampusFlow repository" height="28"></a>

<details>
<summary><b>Engineering detail</b></summary>

<br>

- `campusflow/workflow.py` holds the ticket lifecycle and state transitions
- `campusflow/sla.py` and `campusflow/history.py` compute due times and keep an auditable event trail
- `campusflow/duplicates.py` compares new tickets against open ones before saving
- `campusflow/knowledge_lab.py` powers the troubleshooting quiz
- Ten test modules cover workflow, SLA, SLA queue, history, duplicates, CLI input, event atomicity and the knowledge lab
- Standard library only for the main tests, so it runs on a clean Python 3.12 install

</details>

### Portfolio

**My professional site, live on Render.** Static HTML, CSS and JavaScript with no build step, no dependencies and no backend, so it deploys in under a minute and has nothing to rot.

- Case studies for the projects on this profile, with the trade-offs written out
- Responsive from 360 px phones to wide desktop, keyboard accessible, SEO metadata and Open Graph
- CV download served as a real PDF

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square)
![Render](https://img.shields.io/badge/Render-000000?style=flat-square)

<a href="https://sampotency-portfolio.onrender.com"><img src="https://img.shields.io/badge/Live_Site-2563EB?style=for-the-badge" alt="Visit the live portfolio" height="28"></a>
<a href="https://github.com/sampotency-creator/portfolio"><img src="https://img.shields.io/badge/View_Repository-1F2937?style=for-the-badge" alt="Open the portfolio repository" height="28"></a>

### potency

**Where the Python started.** A public learning repository: a student grade calculator built from fundamentals, then larger experiments as new topics came up. Kept public so the progression stays visible.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square)

<a href="https://github.com/sampotency-creator/potency"><img src="https://img.shields.io/badge/View_Repository-1F2937?style=for-the-badge" alt="Open the potency repository" height="28"></a>

### Recoding exercises

**Two small systems, built to understand the mechanics.** A JSON-backed ticket store that creates, lists and persists tickets across runs, and my first AI integration: the OpenAI Python SDK pointed at Groq's OpenAI-compatible endpoint, with the key loaded from a `.env` file instead of the source.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square)
![JSON](https://img.shields.io/badge/JSON-292929?style=flat-square)
![OpenAI SDK](https://img.shields.io/badge/OpenAI_SDK-412991?style=flat-square)
![dotenv](https://img.shields.io/badge/python--dotenv-ECD53F?style=flat-square)

<a href="https://github.com/sampotency-creator/recoding-excercise"><img src="https://img.shields.io/badge/View_Repository-1F2937?style=for-the-badge" alt="Open the recoding exercises repository" height="28"></a>

### Mystery Island

**A text adventure, designed before it was coded.** Locations, inventory, simple puzzles, and an energy system that ends the run when it is spent. The repository holds the design document; there is no implementation yet, and it is listed here as a design exercise rather than a finished game.

![Design document](https://img.shields.io/badge/Status-design_document-64748B?style=flat-square)

<a href="https://github.com/sampotency-creator/MYSTERY-ISLAND"><img src="https://img.shields.io/badge/View_Repository-1F2937?style=for-the-badge" alt="Open the Mystery Island repository" height="28"></a>

<sub>More repositories: <a href="https://github.com/sampotency-creator?tab=repositories">github.com/sampotency-creator</a></sub>

## GitHub Analytics

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=sampotency-creator&theme=github_dark" alt="Sampotency Okoh's GitHub profile summary: contribution calendar, commits, pull requests, issues and reviews" width="100%">

<img src="https://streak-stats.demolab.com?user=sampotency-creator&hide_border=true&background=0B1220&stroke=1E293B&ring=3B82F6&fire=60A5FA&currStreakLabel=60A5FA&sideLabels=C7D1DD&currStreakNum=FFFFFF&sideNums=FFFFFF&dates=8FA3BF" alt="Contribution streak: current streak, longest streak and total contributions" width="100%">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=sampotency-creator&theme=github_dark" alt="Repository language share across public repositories, dominated by Python" width="49%">
<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=sampotency-creator&theme=github_dark" alt="Public repository and contribution counts for sampotency-creator" width="49%">

</div>

<sub>Cards are rendered from public GitHub data by third-party services. If one fails to load, the live numbers are on my <a href="https://github.com/sampotency-creator">profile</a>.</sub>

## Contribution Activity

<div align="center">

<img src="https://ghchart.rshah.org/3B82F6/sampotency-creator" alt="Contribution graph for sampotency-creator over the last year" width="100%">

</div>

The graph above is my real commit activity. It is thin because the account is new and the work is deliberate: fewer commits, each one a finished piece of a project.

## Engineering Philosophy

1. **Understand the problem before writing code.** If I cannot explain who has the problem and what they do today, I am guessing.
2. **Design the algorithm before the implementation.** Data shapes, state transitions and edge cases come first; the code is the last step.
3. **Build incrementally.** One working piece at a time, committed, so a broken change is easy to find and easy to undo.
4. **Test assumptions.** Duplicates, missing timestamps, expired windows: the interesting cases are the ones that break a system quietly.
5. **Know the technology you use.** A model call, an API contract, a file format. Using something without understanding it is borrowing trouble.
6. **Solve a real problem.** A small tool that removes a genuine manual step is worth more than a large demo nobody needs.

> The goal is not to look like an engineer. The goal is to be one, one honest project at a time.

## Connect

| | |
| --- | --- |
| **LinkedIn** | [sampotency-okoh-034468226](https://www.linkedin.com/in/sampotency-okoh-034468226) |
| **GitHub** | [github.com/sampotency-creator](https://github.com/sampotency-creator) |
| **Portfolio** | [sampotency-portfolio.onrender.com](https://sampotency-portfolio.onrender.com) |
| **Email** | [sampotency@gmail.com](mailto:sampotency@gmail.com) |
| **WhatsApp** | [+234 706 779 6493](https://wa.me/2347067796493?text=Hello%20Sampotency%2C%20I%20visited%20your%20portfolio%20and%20would%20like%20to%20discuss%20a%20professional%20opportunity%20with%20you.) |

---

<div align="center">

<sub><b>Building intelligent software, one verified project at a time.</b></sub>

<sub>Open to internships, fellowships and entry-level engineering roles.</sub>

<sub><a href="https://github.com/sampotency-creator">github.com/sampotency-creator</a></sub>

</div>
