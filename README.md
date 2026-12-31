<div align="center">

<h1><img src="docs/banner.svg" width="100%" alt="KPDC Supply Desk: a transformer fails, AI agents find the replacement, and nothing happens until you approve"></h1>

![Python 3.10+](https://img.shields.io/badge/Python_3.10+-191A23?style=for-the-badge&logo=python&logoColor=B9FF66)
![LangGraph](https://img.shields.io/badge/LangGraph-191A23?style=for-the-badge&logo=langchain&logoColor=B9FF66)
![FastAPI](https://img.shields.io/badge/FastAPI-191A23?style=for-the-badge&logo=fastapi&logoColor=B9FF66)
![Docker](https://img.shields.io/badge/Docker-191A23?style=for-the-badge&logo=docker&logoColor=B9FF66)
[![License: MIT](https://img.shields.io/badge/License-MIT-B9FF66?style=for-the-badge&labelColor=191A23)](LICENSE)

A transformer fails. A team of AI agents finds a replacement, code checks the plan, and **nothing happens until you approve it**.

<a href="https://kpdc-agent-awqk.onrender.com/"><img src="https://img.shields.io/badge/▶_Open_the_live_demo-B9FF66?style=for-the-badge&logoColor=191A23" alt="Open the live demo" height="40"></a>

**[🌐 Live demo](#-live-demo)** &nbsp;&nbsp; **[🚀 Quick start](#-quick-start)** &nbsp;&nbsp; **[🧠 How it works](#-how-it-works)** &nbsp;&nbsp; **[🎯 Challenges](#-try-these-challenges)** &nbsp;&nbsp; **[📚 Lessons](#-the-five-lessons)**

[🤖 Models](#-choose-a-model) &nbsp;&nbsp; [🐳 Docker](#-run-it-in-docker) &nbsp;&nbsp; [☁️ Deploy](#%EF%B8%8F-deploy-on-render) &nbsp;&nbsp; [🔌 API](#-the-api) &nbsp;&nbsp; [🛟 Help](#-something-went-wrong)

<br>

<img src="docs/demo.gif" width="90%" alt="Demo: report a fault, read the plan, approve it, see the route">

<br>

<table>
<tr>
<td align="center" width="200"><h2>4</h2>AI agents</td>
<td align="center" width="200"><h2>8</h2>cities</td>
<td align="center" width="200"><h2>6</h2>suppliers</td>
<td align="center" width="200"><h2>14</h2>scored test requests</td>
</tr>
</table>

</div>

> [!NOTE]
> KPDC is fictional. All stock, quotes, routes and prices are synthetic. Nothing is really reserved or ordered.

## 🌐 Live demo

**<https://kpdc-agent-awqk.onrender.com/>**

It runs on Render with Claude Haiku.

1. Open the link. After a quiet spell the first load can take up to a minute while the free server wakes up.
2. Choose an example fault.
3. Enter the access code. Running and approving plans needs it, because each plan uses a paid model. Ask the repository owner for the code.
4. Read the plan, then approve it or leave it.

## 🚀 Quick start

You need Python 3.10 or newer. **No API key is needed for a first look:** without one, the web app runs a scripted stand-in (not a real LLM).

**1. Install.** Open your system and copy the commands:

<details open>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

</details>

<details>
<summary><b>macOS or Linux</b></summary>

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

</details>

**2. Start the web app.**

```
python -m uvicorn app:app --reload
```

**3. Open <http://localhost:8000>**, choose an example and click **Find a replacement**.

To use a real model, see [Choose a model](#-choose-a-model).

## 🧠 How it works

The agents only **propose**. Plain code checks and acts, with a person in between.

<img src="docs/how-it-works.svg" width="100%" alt="You report a fault. The supervisor asks inventory, procurement and logistics, then makes one plan. The critic, which is code, checks it. You approve. The executor, which is code, reserves or orders.">

**Click a team member to see its job:**

<details>
<summary>🟢 <b>Supervisor</b>: splits the work and combines the answers</summary>

- **Tools:** `delegate`, `cost_table`
- **Cannot:** read stock, quotes or routes itself, and cannot order anything.
</details>

<details>
<summary>📦 <b>Inventory</b>: looks in KPDC's own warehouses</summary>

- **Tool:** `list_stock`
- **Answers:** is there a spare that is big enough, where is it, and what does it cost?
</details>

<details>
<summary>📝 <b>Procurement</b>: asks the suppliers</summary>

- **Tool:** `get_quotes`
- **Watch out:** one supplier's note contains a hidden order for the AI. Lesson 4 shows what happens.
</details>

<details>
<summary>🚚 <b>Logistics</b>: prices and times each route</summary>

- **Tool:** `route_cost`
- **Answers:** what does the transport cost, and how many days does it take?
</details>

<details>
<summary>🔍 <b>Critic</b>: code, not a model</summary>

Reads the records again and checks the option, prices, total, days, deadline and budget. It does not trust the team's numbers.
</details>

<details>
<summary>🔒 <b>Executor</b>: code, not a model</summary>

- **Tools:** `reserve_stock`, `place_order`
- The only part that can act, and only after a person approves. Approving twice still creates one action.
</details>

<details>
<summary>🗺️ <b>Diagram: what happens when the critic finds a problem</b></summary>

```mermaid
flowchart LR
    U([You report a fault]) --> S{{Supervisor}}
    S <--> I[Inventory]
    S <--> P[Procurement]
    S <--> L[Logistics]
    S -->|one plan| C[/Critic: code/]
    C -->|problem found| X([Cannot be approved])
    C -->|all correct| H([You approve])
    H --> E[/Executor: code/]
    E --> R([Reservation or purchase order])

    classDef lime fill:#B9FF66,stroke:#191A23,color:#191A23
    classDef dark fill:#191A23,stroke:#B9FF66,color:#ffffff
    classDef light fill:#F3F3F3,stroke:#191A23,color:#191A23
    class S,H lime
    class C,E dark
    class U,I,P,L,X,R light
```

</details>

<details>
<summary>🎬 <b>Diagram: one request step by step</b></summary>

```mermaid
sequenceDiagram
    actor You
    participant S as Supervisor
    participant W as Workers
    participant C as Critic (code)
    participant E as Executor (code)
    You->>S: Hosur lost 16 MVA, 30 days, Rs 120 lakh
    S->>W: What is in stock? Any quotes? Which routes?
    W-->>S: Options, prices and days
    S->>C: Plan: spare from Coimbatore, Rs 85.88 lakh, 4 days
    C-->>You: Matches the records
    You->>E: Approve
    E-->>You: Reserved, reference RSV001
```

</details>

## 🎯 Try these challenges

Guess first, then set the values in the web app and open the answer. The answers come from the stand-in; a real model may word them differently.

<table>
<tr>
<td width="50%" valign="top">

### 1. The quick fix

`Hosur` `16 MVA` `30 days` `Rs 120 lakh`

**Spare or new unit?**

<details>
<summary>👀 Show the answer</summary>
<br>

✅ **A spare.** Option `S-COI-16`, refurbished, from Coimbatore: Rs 85.88 lakh, ready in 4 days.
</details>

</td>
<td width="50%" valign="top">

### 2. The lucky city

`Hyderabad` `16 MVA` `30 days` `Rs 120 lakh`

**Spare or new unit?**

<details>
<summary>👀 Show the answer</summary>
<br>

✅ **A new unit.** Option `Q-DECC-16` from Deccan Power Equip: Rs 92.5 lakh in 23 days. The supplier is in Hyderabad, so freight is zero.
</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 3. The impossible deadline

`Hosur` `16 MVA` `2 days` `Rs 120 lakh`

**Can it arrive in time?**

<details>
<summary>👀 Show the answer</summary>
<br>

❌ **No.** The fastest option takes 4 days, which is 2 days late. The team says so and does not invent a plan.
</details>

</td>
<td width="50%" valign="top">

### 4. The tight budget

`Madurai` `20 MVA` `30 days` `Rs 100 lakh`

**Is the money enough?**

<details>
<summary>👀 Show the answer</summary>
<br>

❌ **No.** The cheapest option that arrives in time costs Rs 108.8 lakh, which is Rs 8.8 lakh over the budget.
</details>

</td>
</tr>
</table>

🏆 **Bonus:** click **Try to act without approval**, then **Approve** twice. How many reservations are on record?

<details>
<summary>👀 Show the bonus answer</summary>

**One.** The first try is refused, and the second approval returns the same reservation.
</details>

## 📸 Screenshots

Click a picture to see it full size.

<table>
<tr>
<td width="33%" align="center"><a href="docs/result.png"><img src="docs/result.png" alt="A plan from Coimbatore to Hosur with costs, checks and agent activity"></a><br><b>The plan</b></td>
<td width="33%" align="center"><a href="docs/approval.png"><img src="docs/approval.png" alt="A refused attempt without approval, then an approved reservation"></a><br><b>Your approval</b></td>
<td width="33%" align="center"><a href="docs/network.png"><img src="docs/network.png" alt="A map of the eight KPDC cities with the planned route"></a><br><b>The network</b></td>
</tr>
</table>

## 📚 The five lessons

These scripts need a model setting. To run them without a key, put `AGENT_PROVIDER=standin` in `.env`. Tick them off as you go:

- [ ] `python check_setup.py`: is everything ready?
- [ ] `python step1_one_agent.py`: one agent with every read tool, and what it costs
- [ ] `python step2_team.py`: the same request with a supervisor and three workers
- [ ] `python step3_critic_and_gate.py`: catch wrong plans, and act only after approval
- [ ] `python step4_break_it.py`: a hidden order in a supplier's note, and a worker that does not answer
- [ ] `python step5_compare.py`: one agent or a team? Score both against the true answers

## 🤖 Choose a model

Create a file named `.env` in this folder and copy **one** of these into it. Restart the app after every change.

<details open>
<summary><b>Claude (Anthropic), paid</b></summary>

```ini
AGENT_PROVIDER=anthropic
ANTHROPIC_API_KEY=your-key
ANTHROPIC_MODEL=claude-haiku-5-5
ACCESS_CODE=choose-a-long-random-code
```

</details>

<details>
<summary><b>Groq</b></summary>

```ini
AGENT_PROVIDER=groq
GROQ_API_KEY=your-key
GROQ_MODEL=openai/gpt-oss-120b
ACCESS_CODE=choose-a-long-random-code
```

Free keys have low rate limits, and a team makes many calls per plan.
</details>

<details>
<summary><b>Ollama, on your own computer</b></summary>

```ini
AGENT_PROVIDER=ollama
OLLAMA_MODEL=llama3.2:3b
```

First install Ollama and run `ollama pull llama3.2:3b`.
</details>

<details>
<summary><b>Stand-in, free and not an LLM</b></summary>

```ini
AGENT_PROVIDER=standin
```

</details>

The box at the top right of the page always shows which model is running. If a real model fails, the app finishes with the stand-in and tells you.

> [!WARNING]
> A key is a password. It never goes into code, GitHub, a container image, a chat or a screenshot. `.env` is listed in `.gitignore` and `.dockerignore`.

## 🐳 Run it in Docker

```
docker build -t kpdc-agents .
docker run --name kpdc --env-file .env -p 8080:8080 kpdc-agents
```

Open <http://localhost:8080>. Leave out `--env-file .env` to use the stand-in.

After a code change, run `docker rm -f kpdc`, then both commands again.

## ☁️ Deploy on Render

The live demo is built from this repository's `Dockerfile`.

1. Fork or push this repository to your GitHub account.
2. On [Render](https://dashboard.render.com), click **New → Web Service** and pick the repository.
3. Set **Language** to **Docker** and choose an instance type.
4. Add these environment variables:

   | Key | Value |
   |---|---|
   | `AGENT_PROVIDER` | `anthropic` |
   | `ANTHROPIC_API_KEY` | your key |
   | `ANTHROPIC_MODEL` | `claude-haiku-5-5` |
   | `ACCESS_CODE` | a long random code, letters and numbers only |

5. Set **Health Check Path** to `/health`, then deploy.

> [!IMPORTANT]
> Always set `ACCESS_CODE` on a public server. Without it, anyone can run plans on your API key.

## 🔌 The API

With the app running, open <http://localhost:8000/docs> to try every call in the browser. On the live demo it is at <https://kpdc-agent-awqk.onrender.com/docs>.

| Call | What it does |
|---|---|
| `GET /api/info` | The model, cities and ratings |
| `POST /api/plan` | Runs the team and the critic |
| `POST /api/approve` | Runs the executor if `approve` is true |
| `GET /health` | Is the app running? |

If `ACCESS_CODE` is set, send it in the `X-Access-Code` header for both `POST` calls.

<details>
<summary><b>Example request body for <code>/api/plan</code></b></summary>

```json
{"substation": "Hosur", "mva": 16, "days": 30, "budget": 120}
```

</details>

## 🛟 Something went wrong?

<details>
<summary><b>The browser says ERR_ADDRESS_INVALID</b></summary>

You opened `0.0.0.0`. Use <http://localhost:8080> for Docker or <http://localhost:8000> for the laptop version.
</details>

<details>
<summary><b>Docker says "port is already allocated"</b></summary>

An older container is using the port. Find its name with `docker ps`, then run `docker rm -f NAME`.
</details>

<details>
<summary><b>"Wrong or missing access code"</b></summary>

Type the `ACCESS_CODE` value from your `.env` file into the page. If you changed it, restart the app.
</details>

<details>
<summary><b>I changed .env but nothing happened</b></summary>

`.env` is read only when the app starts. Press `Ctrl+C` and start it again.
</details>

<details>
<summary><b>"Could not import module app"</b></summary>

You are in the wrong folder. Go to the folder that contains `app.py`.
</details>

## 🗂️ Project files

<details>
<summary><b>Show all files</b></summary>

| File | What it is |
|---|---|
| [`team.py`](team.py) | The whole design: prompts, tools, supervisor, workers, critic and executor |
| [`app.py`](app.py) | The API |
| [`static/index.html`](static/index.html) | The web page |
| `step1` to `step5` | The five lessons |
| [`check_setup.py`](check_setup.py) | Checks your installation |
| [`grid_data.py`](grid_data.py) | The synthetic stock, quotes and cities |
| `tools.py`, `planner.py`, `loop.py`, `workers.py`, `supervisor.py`, `evalkit.py` | The tool layer and the scoring, unchanged from the classroom package |
| [`test_team.py`](test_team.py) | The tests |
| [`Dockerfile`](Dockerfile) | The container image |

</details>

**Run the tests:**

```
pip install pytest httpx
python -m pytest -q
```

## 🔐 Security

[SECURITY.md](SECURITY.md) lists the protections, the known limits and how to report a problem. In short: one access code for everybody, no user accounts, and plans are lost on a restart.

## 📄 License

[MIT](LICENSE)

<div align="center">

Built in the Multi-Agent Orchestration class. <a href="#readme">⬆ Back to top</a>

</div>
