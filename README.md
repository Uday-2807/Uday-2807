<h1 align="center">Hey, I'm Uday 👋</h1>

<p align="center">
  <b>Developer in the making. Building projects, learning Linux and cybersecurity along the way.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-Vite-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Node.js-backend-339933?logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-backend-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-database-4169E1?logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-backend-3ECF8E?logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-containers-2496ED?logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-learning-FCC624?logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Cybersecurity-learning-red" />
</p>

---

## 🧭 Quick Navigation

[🚀 Projects](#-projects) · [🛠️ Tech Stack](#️-tech-stack) · [🐧 Linux & Security](#-linux--cybersecurity) · [📊 Stats](#-github-stats) · [📫 Contact](#-contact)

---

## 🚀 Projects

<p align="center">
  <a href="https://github.com/Uday-2807/FlowForge">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=Uday-2807&repo=FlowForge&theme=radical" />
  </a>
  <a href="https://github.com/Uday-2807/E-Waste">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=Uday-2807&repo=E-Waste&theme=radical" />
  </a>
  <a href="https://github.com/Uday-2807/GRIDPOINT-Warehouse-Optimizer">
    <img src="https://github-readme-stats.vercel.app/api/pin/?username=Uday-2807&repo=GRIDPOINT-Warehouse-Optimizer&theme=radical" />
  </a>
</p>

<details>
<summary><b>⚙️ FlowForge: Workflow Automation Engine</b> (click to expand)</summary>

<br>

A workflow automation engine, like a small Zapier, built from scratch. You describe a workflow as a list of steps, and FlowForge runs it for you in the right order, with data passing between steps, automatic retries, and a full log of every attempt.

**Highlights**
- Dependency-aware execution: steps declare what they depend on, loops are rejected, and one failed step only skips the steps that depend on it
- Three ways to start a workflow: a Run now button, a webhook with a secret token, or an interval schedule
- Retries with exponential backoff, and a step-by-step run timeline in the UI
- Separate API and worker processes, with PostgreSQL as the job queue
- HTTP and email steps (email goes through an HTTP API, because many cloud hosts block SMTP)
- 25 automated tests, and the whole stack starts with one `docker compose up`

**Built with:** Python, FastAPI, PostgreSQL, React, Vite, Docker

```mermaid
flowchart LR
    A[Webhook, schedule or Run now] --> B[API saves a pending run]
    B --> C[Worker claims the run]
    C --> D[Steps run in dependency order with retries]
    D --> E[Every attempt is logged in PostgreSQL]
```

🔗 [View on GitHub](https://github.com/Uday-2807/FlowForge)

</details>

<details>
<summary><b>🌱 EcoLoop: E-Waste Management Platform</b> (click to expand)</summary>

<br>

An AI-powered e-waste management platform for responsible disposal, recycling and component reuse, with doorstep pickup. Built as an academic engineering capstone project.

**Highlights**
- Device scanner that identifies the item and shows its visible condition
- Doorstep pickup: schedule, track and cancel requests
- Separate customer, recycler and admin dashboards
- Admin review of recycler applications
- Component marketplace with cart and checkout
- Reco, an AI chatbot powered by the Gemini API

**Built with:** React, Vite, Supabase, Node.js, Python, Gemini API

```mermaid
flowchart LR
    A[Scan Device] --> B[Review Results]
    B --> C[Request Pickup]
    C --> D[Recycler Handles Pickup]
    D --> E[Admin Oversees]
```

🔗 [View on GitHub](https://github.com/Uday-2807/E-Waste)

</details>

<details>
<summary><b>📦 GRIDPOINT: Warehouse Optimizer</b> (click to expand)</summary>

<br>

A warehouse optimization project with a web interface (landing page + main app), a Node.js server, and Python-based optimization code with its own data.

**Project structure**
- `index.html` and `landing.html`: the web interface
- `server.js`: the Node.js server
- `Optimization/`: the optimization code
- `Data/`: the project data
- `requirements.txt`: Python dependencies

**Built with:** HTML, Node.js, Python

🔗 [View on GitHub](https://github.com/Uday-2807/GRIDPOINT-Warehouse-Optimizer)

</details>

---

## 🛠️ Tech Stack

| Area | Tools |
|------|-------|
| **Languages** | JavaScript, Python |
| **Frontend** | React, Vite, HTML |
| **Backend** | Node.js, FastAPI, Supabase |
| **Database** | PostgreSQL, Supabase |
| **DevOps & Testing** | Docker, Docker Compose, pytest |
| **AI** | Gemini API |
| **Dev Setup** | Windows + WSL (Kali Linux) |

---

## 🐧 Linux & Cybersecurity

<details>
<summary><b>Currently learning</b> (click to expand)</summary>

<br>

I'm a beginner here, and I'm learning in public.

- Using **Kali Linux on WSL** for my dev environment
- Getting comfortable with the Linux terminal
- Learning cybersecurity fundamentals

</details>

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Uday-2807&show_icons=true&theme=radical" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Uday-2807&layout=compact&theme=radical" />
</p>

---

## 📫 Contact

<p align="center">
  <a href="https://github.com/Uday-2807"><img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/uday-k-6a7094423/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white" /></a>
  <a href="mailto:udayk.tech10@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white" /></a>
</p>

<p align="center"><i>Still learning, still building. ⚡</i></p>
