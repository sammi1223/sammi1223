# Sammy Kang

I’m a senior software engineer working on **full-stack web applications** and **applied AI**. I like problems where a model can make a useful suggestion, but the person using the software still needs to understand and correct it.

## Featured project · [Triage Lab](https://github.com/sammi1223/triage-lab)

A support ticket says *“Can I get a PDF for last month?”* A person might recognize a billing question. A simple text classifier can miss it entirely.

Triage Lab shows when that happens. You can inspect the closest training example, adjust the cutoff for automatic routing and save a correction. Try saving competing decisions in two tabs to see how the API protects the first edit.

| Area | What to look for |
| --- | --- |
| Applied AI | [Text classification](https://github.com/sammi1223/triage-lab/blob/main/model.py) and [evaluation cases](https://github.com/sammi1223/triage-lab/blob/main/examples.json) that expose ambiguous requests and unknown words |
| Software engineering | [Concurrent writes and regression tests](https://github.com/sammi1223/triage-lab/blob/main/test_triage.py) for duplicate submissions and stale edits |
| Full-stack development | [Browser interactions](https://github.com/sammi1223/triage-lab/blob/main/app.js) connected to a [Python API and SQLite](https://github.com/sammi1223/triage-lab/blob/main/server.py) |

[Run the sample locally](https://github.com/sammi1223/triage-lab#run-locally) · [Read the design decisions](https://github.com/sammi1223/triage-lab#design-decisions)

## Other work

- **AI agents** — I’ve worked on dashboards that show why a task paused, what input it needs and when it can resume.
- **Real-time web apps** — I’ve worked on browser-based motion tracking, including avatar animation and a local Python processing path over WebSockets.

I use Python, FastAPI, PostgreSQL, JavaScript, TypeScript, React and Next.js. My testing tools include Python’s unittest, Vitest and Playwright.
