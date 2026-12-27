# Sammy Kang

I’m a senior software engineer working across **embedded systems, IoT, full-stack web applications and applied AI**. I build tools that help engineers trace failures from the first sensor reading to the decision an AI agent makes.

## Flagship project · [Sensor Triage Lab](https://github.com/sammi1223/sensor-triage-lab)

[**Try the live demo ↗**](https://sammi1223.github.io/sensor-triage-demo/) · [**Full repository**](https://github.com/sammi1223/sensor-triage-lab) · [Browser demo source](https://github.com/sammi1223/sensor-triage-demo)

An I²C sensor stops responding. Where would you put the first two probes?

In this simulated burst, the sensor supply falls to **2.73 V** while the regulator output holds at **3.29 V**. Three probes go unanswered. I’d check the voltage drop along the sensor feed and ground return first.

[![Sensor Triage Lab dashboard showing a steady source voltage, repeated sensor voltage dips and missed I²C acknowledgements](assets/sensor-triage-lab.png)](https://sammi1223.github.io/sensor-triage-demo/)

Switch from **Sensor rail dip** to **Supply sag** to see how the diagnosis changes when both voltages fall together. Then open **Explore AI review** to compare the agents’ recommendations. The demo runs in your browser with simulated readings and recorded model responses.

- [**IoT**](https://github.com/sammi1223/sensor-triage-lab/blob/main/gateway/dashboard.py) — I built a Python gateway that validates telemetry, rejects incomplete captures and streams readings to a dashboard with an event log and CSV export.
- [**Embedded systems**](https://github.com/sammi1223/sensor-triage-lab/blob/main/firmware/esp32/main.cpp) — I wrote ESP32 firmware in C++ to sample two voltage channels, check I²C acknowledgements and trigger a controlled load pulse. A shared C monitor uses separate alarm and recovery thresholds.
- [**PCB troubleshooting**](https://github.com/sammi1223/sensor-triage-lab/blob/main/hardware/fabrication/README.md) — I designed and routed a two-layer KiCad fixture with five test points to isolate supply and bus faults. The layout passed design-rule checks. Physical validation is pending.
- [**Multi-agent AI**](https://github.com/sammi1223/sensor-triage-lab/blob/main/gateway/agents.py) — I gave one local model two roles, power engineer and protocol engineer. The coordinator checks their votes against the measurements and flags disagreements or missing evidence for human review.

## More projects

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
