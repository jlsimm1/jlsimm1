# Jeffery Simmons

**I build software with a team of AI agents, and I train and evaluate AI models.**

I plan in Claude, build with Claude Code and Google Antigravity, and ship through tested pipelines on GitHub. I also work as a contract generative AI expert: I write and test difficult prompts, grade model responses for logic, accuracy and tone, and give RLHF feedback. And I run [Jeffery](https://jeffery.consulting), an AI consulting practice that advises businesses on where generative AI fits in their operations and how to put it to work.

Before AI, I spent more than 20 years owning and running businesses in construction and mortgage lending. I build software the way I ran those companies: decide what matters, ship it, and keep it accountable.

> Most of my code lives in private repositories. The projects are live at the links below.

## How I work: a team of AI agents

I run a layered team of about 28 AI agents that develops several products at the same time. The agents finalize the specs and build the code; I review everything and make the changes.

```mermaid
flowchart TD
    J["Me: direction and final review"] --> L["Lead agent: overall plan and specs"]
    L --> M1["Manager agent, product 1"]
    L --> M2["Manager agent, product 2"]
    L --> M3["Manager agent, product 3"]
    M1 --> C["Coding agents: build runs"]
    M2 --> C
    M3 --> C
    C --> R["Read-only reviewer: tests each release at quality gates"]
    R --> J
    S["Scheduled agent, every 2 hours: keeps stalled work moving"] -.-> F[("Shared status files")]
    O["Maintenance agent: hosting, kits, backups"] -.-> F
    L -.-> F
```

- **A lead agent** oversees the overall plan and writes the specs. Each product has **a manager agent** that turns specs into build runs for **a coding agent**.
- **A read-only reviewer** tests each release at set quality gates and probes for real failures, such as data leaking through text masking.
- **A maintenance agent** handles hosting setups, writes kits and runs backups. **A scheduled agent** runs every two hours to keep stalled work moving.
- **Everything lives in shared status files, not chat,** so any agent can pick up where another left off.

The full write-up, with the build path and real review examples: [agent-software-studio](https://github.com/jlsimm1/agent-software-studio).

I run a separate team of projects in Google Gemini with the same process.

## Featured work

| Project | What it is | Status | Built with |
| --- | --- | --- | --- |
| [Annarium](https://annarium.com) ([case study](https://github.com/jlsimm1/annarium-case-study)) | A private-life suite of 22 AI agents that run on the customer's own computer, not on a server. Its Memory agent turns a person's photo and video folders into a private page of their years without moving or editing a single file; other agents cover health, money, entertainment and more. Customer accounts with encrypted personal details, and agents kept apart so each reads only its own data. | In development | Python, PHP, MySQL, GitHub Actions |
| [GridHelm](https://github.com/jlsimm1/gridhelm-case-study) | A command center for racing teams: one subscription and one sign-in for every part of running a team, with eight roles and one access table, a walled-off space for each team, and modules for sponsorship, crew and race operations. Replaces ten earlier single-purpose racing sites. | Private preview | PHP, MySQL, GitHub Actions |
| [Gig board for musicians and venues](https://github.com/jlsimm1/musician-gig-board) | A free, two-way gig board: hosts post dates with the pay always shown, acts share an availability booking page, and verified pay reports show what venues really pay without naming the act. | Private preview | PHP, MySQL, GitHub Actions |
| [thinkwillett.com](https://thinkwillett.com) ([case study](https://github.com/jlsimm1/thinkwillett-case-study)) | Book ratings, reviews and summaries organized by the reviewer's profession, with member accounts. Every deploy first runs an end-to-end test of the accounts against a real database. | Beta | PHP, MySQL, GitHub Actions |
| [U BBQ LLC](https://ubbqllc.com) | Site for an onsite barbecue catering and smoker-trailer rental business: a page per rental unit, a booking form, and a journal of more than 30 articles. | Live | PHP, GitHub Actions |
| [jeffery.consulting](https://jeffery.consulting) | My AI advisory practice: service and pricing pages, published insights, and a tested deploy pipeline. | Live | HTML, CSS, GitHub Actions |
| Private estate website (confidential) | A content site for a private hospitality property, with a journal and RSS feed. A custom build tool generates the pages from plain-text sources, so a new article is one file. | Live | HTML, Node.js |

## In development

Four products my Google Antigravity agent team is building now. The names are working names, and the previews are not public yet. Each one runs automated checks before every deploy.

| Project | What it is | Built with |
| --- | --- | --- |
| PawBeacon | A privacy-first lost-and-found pet finder for Northeast Ohio. Owners post a lost or found pet in about a minute, sightings within 10 miles are matched automatically, and a map filters alerts by ZIP code and distance. Photo location data is stripped on upload, owners and finders message each other without exposing contact details, and every alert gets a printable QR-code flyer. Also includes community boards, a verified shelter directory, a "Happy Tails" reunion gallery and emergency guides. | PHP (Laravel), MariaDB, Leaflet |
| LoreLine | A citation-backed encyclopedia of the stories behind songs, films, TV and books. A publish gate keeps a page from going live until it has at least 350 words of original commentary, two verified primary sources and two lore sections, and no full lyrics or scripts. It includes an editorial admin with a review workflow, structured data for search engines, click-to-load video and music embeds, and a one-click 45-second video script for each entry. | PHP, MariaDB, Python |
| SevenLinks | A daily puzzle: connect two unrelated ideas in seven hops or fewer across a knowledge graph of 100 topics, from astronomy to cinema. An offline Python pipeline builds each puzzle with a shortest-path search, proves it has no dead ends and keeps a 30-day cache. Par scores, hints, streaks, a past-puzzle archive, friend challenges, a live leaderboard and a spoiler-free share card. | JavaScript, PHP, MariaDB, Python |
| [Chrono-City](https://github.com/jlsimm1/chrono-city) | A point-and-click time-travel adventure set in real cities, with public code. Each city is a JSON pack, starting with a three-act campaign in Canton, Ohio, and a Python pipeline builds new cities from Wikidata, Wikipedia and OpenStreetMap, then proves each one can be finished. Seven cities are playable. | JavaScript, Python, GitHub Actions |

## How I build

- **Plan first, then build.** The plan is written in Claude and handed to Claude Code as a brief: the goal, the rules, and how to test it.
- **Nothing ships untested.** Automated tests run before a deploy, and a check of the live site runs after it.
- **Every change is reversible.** All work goes through version control, so any change can be undone and redeployed.
- **Secrets stay out of the code.** Logins and keys live only in the deploy system's secret store, never in a repository.
- **Backups are part of the job.** Encrypted nightly off-site backups, with a written restore procedure.

## Tools I use every day

Claude, Claude Code, Google Antigravity, ChatGPT, Gemini, Grok, Perplexity · GitHub, GitHub Actions, cPanel hosting, Visual Studio · Google Workspace, Microsoft Office, Dropbox, Canva

## About me

- Generative AI subject matter expert (contract) for Outlier AI and Handshake AI since November 2025: model training and evaluation, prompt writing, RLHF.
- Founder of Jeffery, an AI consulting practice, since 2025.
- Working toward a B.S. in Artificial Intelligence in Business, with an accelerated M.S. pathway (Stark State College, then Arizona State University). Taking the Claude Academy courses.
- Led a project team in the IBM SkillsBuild AI Experiential Learning Lab that helped build an AI prototype with IBM watsonx.
- U.S. Army Reserve veteran (Automated Logistics Specialist, honorable discharge).

## Open to work

Remote AI work, contract or full-time: building with AI coding tools, AI training and evaluation, and AI operations and project roles.

- Email: simmons@jeffery.consulting
- Web: [jeffery.consulting](https://jeffery.consulting)
- LinkedIn: [linkedin.com/in/jlsimm](https://www.linkedin.com/in/jlsimm)
