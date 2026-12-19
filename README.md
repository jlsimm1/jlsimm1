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

I run a separate team of projects in Google Gemini with the same process.

## Featured work

| Project | What it is | Status | Built with |
| --- | --- | --- | --- |
| [Annarium](https://annarium.com) | A suite of twenty-two AI agents that automates everyday personal tasks. Its chronicle agent turns the photos and videos already on your computer into a written, mapped chronicle of your years; other agents cover health, money and entertainment. Customer accounts, agent code that runs on the customer's own machine, an API, a web front end, a database and background workers for long-running jobs. | Private beta, close to launch | Python (FastAPI), Next.js, MySQL, GitHub Actions |
| Motorsports software suite (confidential) | A full-service software suite for professional race teams, from telemetry data to marketing: a ten-site platform covering team operations, crew, partners, fans and data. | Private preview | PHP, Python |
| [thinkwillett.com](https://thinkwillett.com) | Book ratings, reviews and summaries organized by the reviewer's profession, with member accounts. Every deploy first runs an end-to-end test of the accounts against a real database. | Beta | PHP, MySQL, GitHub Actions |
| [U BBQ LLC](https://ubbqllc.com) | Site for an onsite barbecue catering and smoker-trailer rental business: a page per rental unit, a booking form, and a journal of more than 30 articles. | Live | PHP, GitHub Actions |
| [jeffery.consulting](https://jeffery.consulting) | My AI advisory practice: service and pricing pages, published insights, and a tested deploy pipeline. | Live | HTML, CSS, GitHub Actions |
| Private estate website (confidential) | A content site for a private hospitality property, with a journal and RSS feed. A custom build tool generates the pages from plain-text sources, so a new article is one file. | Live | HTML, Node.js |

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

- Web: [jeffery.consulting](https://jeffery.consulting)
- LinkedIn: [linkedin.com/in/jlsimm](https://www.linkedin.com/in/jlsimm)
