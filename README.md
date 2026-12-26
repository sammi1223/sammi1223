# Sammy Kang

I’m a senior software engineer working on **full-stack web applications** and **applied AI**. I’m interested in what happens when a model makes a mistake, two users edit the same record or a system runs out of resources.

## Selected projects

### [Triage Lab](https://github.com/sammi1223/triage-lab) · [Try the live demo ↗](https://sammi1223.github.io/triage-lab/)

A customer asks for “a PDF for last month.” The classifier misses the billing intent. Change “PDF” to “invoice” and inspect how the prediction changes. The browser demo runs locally on your device. The Python version adds an HTTP API and versioned SQLite writes.

[Routing model](https://github.com/sammi1223/triage-lab/blob/main/model.py) · [Concurrent review tests](https://github.com/sammi1223/triage-lab/blob/main/test_triage.py)

### [Model Fit](https://github.com/sammi1223/model-fit)

Which language models fit in 12 GiB of GPU memory? A React dashboard and a Next.js API compare four synthetic profiles. Adjust context length and concurrent sessions to see why changing weight precision only solves part of the problem.

[React UI](https://github.com/sammi1223/model-fit/blob/main/pages/index.js) · [Estimator](https://github.com/sammi1223/model-fit/blob/main/fit.mjs) · [Browser tests](https://github.com/sammi1223/model-fit/blob/main/smoke.mjs)

### [Agent Eval Kit](https://github.com/sammi1223/agent-eval-kit)

A support agent gets all eight answers right, yet one answer has no supporting lookup. This Python harness replays synthetic traces to check evidence, tool budgets and retry behavior. It reports which cases improved or regressed between two policies.

[Scoring rules](https://github.com/sammi1223/agent-eval-kit/blob/main/evaluate.py) · [Example trace](https://github.com/sammi1223/agent-eval-kit/blob/main/example.jsonl)

### [Offline Report Kit](https://github.com/sammi1223/offline-report-kit)

Four dashboards work offline with saved JSON exports from Plane, Langfuse, Zulip and Formbricks. Open a sample, compare two releases or filter unfinished survey responses. The files stay on your device.

[Download the kit](https://github.com/sammi1223/offline-report-kit/archive/refs/heads/main.zip) · [Browser tests](https://github.com/sammi1223/offline-report-kit/blob/main/browser.mjs) · [Test results](https://github.com/sammi1223/offline-report-kit/actions/workflows/checks.yml)

## Other work

- **AI agents** — I’ve worked on dashboards that show why a task paused, what input it needs and when it can resume.
- **Real-time web apps** — I’ve worked on browser-based motion tracking, including avatar animation and a local Python processing path over WebSockets.

I use Python, FastAPI, PostgreSQL, JavaScript, TypeScript, React and Next.js. My testing tools include Python’s unittest, Vitest and Playwright.
