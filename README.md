<h1 align="center">René Cano</h1>

<p align="center">
  <b>Computer Engineering student · Tecnológico de Monterrey</b><br>
  I build applied AI systems that real organizations actually use: reinforcement learning,<br>
  3D forensic reconstruction, and full-stack platforms with tests, metrics and documentation.
</p>

<p align="center">
  <a href="https://renecano.com"><img src="https://img.shields.io/badge/Portfolio-renecano.com-111111?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/rene-emiliano-cano-fuentes"><img src="https://img.shields.io/badge/LinkedIn-René%20Cano-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:renecano.f@gmail.com"><img src="https://img.shields.io/badge/Email-renecano.f%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

---

### About

5th-semester **B.S. in Computer Technologies Engineering (ITC)** at Tec de Monterrey, Campus Toluca.
Most of my work is built for real stakeholders: forensic crash experts at **CESVI México**, the **Mexican Navy (SEMAR)**, and the NGO **Eco Urban A.C.** I also train for **ICPC** competitive programming in C++.

### Highlights

| | Recognition | Project |
|:-:|---|---|
| 🥇 | **1st place ×2** · Expo Ingenierías Aug–Dec 2026 (Digital Prototype + Entrepreneurship) | Croquis |
| 🥇 | **1st place** · Expo Ingenierías Jan–Jun 2026 | UrbanMind X |
| 🥉 | **3rd place** · LiverHack 2026, El Puerto de Liverpool | LivHire |
| 🏅 | **4th place, Mexico hub** · Hack-Nation 7 Global AI Hackathon, World Bank track | Helada |
| 🏅 | **Top 3 Digital Prototype** · Expo Ingeniería, Campus Toluca | Fork/Join DAG Visualizer |
| 📰 | Press coverage for an educational game delivered to an NGO | Mixtle al rescate |

---

### Featured work

#### Croquis · Crash reconstruction for forensic experts
Platform built with the crash experts at **CESVI México**. An expert narrates the incident or loads a case report in PDF; Croquis analyzes the case, works out the physics and reconstructs the collision in 3D, including multi-vehicle pileups.

- Scene described as a JSON spec and rendered in **Unity** (3D requested by CESVI)
- Web app deployed on **Vercel**; designed around how CESVI's experts actually work
- **1st place in two categories**, Expo Ingenierías Aug–Dec 2026

[Repository](https://github.com/renecano/croquis)

#### UrbanMind X · Reinforcement learning for traffic signals
PPO agent that controls the signals of a real Toluca intersection (Venustiano Carranza × Blvd. Pino Suárez), trained on a SUMO microsimulation through a custom Gymnasium environment.

- **78.2% lower average wait time** vs. fixed-time baseline (303.3 s → 66 s per vehicle)
- Stable-Baselines3 · SUMO/TraCI · Three.js + Chart.js public dashboard
- Published as a scientific poster and an APA 7 paper · **1st place**, Expo Ingenierías Jan–Jun 2026

[Live demo](https://anmindx.netlify.app) · [Repository](https://github.com/renecano/urbanmindx)

#### Helada · Frost alerts per farm plot *(team project)*
Frost warnings for rain-fed corn growers in the Toluca, Ixtlahuaca and Atlacomulco valleys, delivered as WhatsApp voice notes, plus a planting calendar and a PDF evidence pack for the state's PASACME program.

- Calibrated LightGBM model · FastAPI + SQLite local-first with a hash-chained append-only log
- Offline PWA with the model ported to JS · AWS CDK serverless · ~2,150 tests
- My role: problem framing and mapping to judging criteria, demo video script and field footage, mobile testing and QA
- **4th place, Mexico hub** · Hack-Nation 7, World Bank "Small AI for Development" (Agriculture)

[Live](https://helada.app) · [Repository](https://github.com/frogzdany/helada-app)

#### LivHire · AI-powered applicant tracking system *(team of 4)*
Internal hiring platform for El Puerto de Liverpool's hiring managers, talent acquisition and HR business partners, covering the full lifecycle of a job opening. Deployed with Google Calendar integration, real email delivery and an MCP server. **3rd place**, LiverHack 2026.

#### Mixtle al rescate · Educational game for an NGO *(team project)*
Game for 1st–3rd graders about caring for animals and recycling, built for **Eco Urban A.C.** (Toluca) with a local ringtail-cat mascot. Handed over to the NGO, who now run it on their own domain. Presented at a press conference and covered by local news.

[Play it](https://mixtle.org)

#### PMS · Sargassum drift simulation for SEMAR *(team project)*
Python web app that simulates sargassum movement around the Yucatán Peninsula with a Brownian particle model, with a guided walkthrough of each feature. Iterating on feedback from the Mexican Navy.

[Prototype](https://github.com/renecano/sargazo_prototipo)

#### Urban OS · Algorithmic engine for a smart city
C++ CLI that integrates four algorithmic modules. As **Integration Architect** I owned the repository, PR flow and architecture; the team integrated all four modules and earned a perfect score.

[Repository](https://github.com/renecano/T3repository)

---

### More projects

| Project | What it is | Stack |
|---|---|---|
| [AgentBuyer](https://github.com/renecano/AgentBuyer) | Buyer-agent protocol with cryptographic purchase mandates | Python |
| PackFlow | 3D bin packing with reinforcement learning | MaskablePPO · Gymnasium · FastAPI · React/Three.js |
| [CESVI RAT](https://github.com/renecano/cesvi-rat) | Forensic accident platform; I designed the 54-table schema as DB coordinator | Laravel · MySQL · CRASH3 |
| [FakeNewsDetector AI](https://github.com/renecano/FakeNewsDetectorAI) | Reliable / Doubtful / Fake classifier with pseudoscience heuristics (99.84% val. acc. on ~8.5k articles) | RoBERTa · Gradio · REST |
| [NeuroFocusAI](https://github.com/renecano/NeuroFocusAI) | Real-time attention-state detection from a webcam | MediaPipe · OpenCV |
| [IoT Plant Monitor](https://github.com/renecano/IoT-Plant-Monitoring-System-ESP8266-MQTT-Flask-SQLite) | End-to-end sensor pipeline with live dashboard | ESP8266 · MQTT · Flask · SQLite |
| [Fork/Join DAG Visualizer](https://github.com/renecano/grafos-fork-join-visualizer) | Loads DAGs and generates parallel Fork/Join code (Top 3 prototype) | Java · JavaFX |
| [Sales & Inventory](https://github.com/renecano/ventas-inventario-streamlit) | Sales and inventory tracking for small businesses | Streamlit · PostgreSQL |

---

### Tech stack

| | |
|---|---|
| **Languages** | Python · C++ · Java · JavaScript · PHP · C · SQL · MATLAB |
| **AI / ML** | PyTorch · Stable-Baselines3 · Gymnasium · HuggingFace Transformers · LightGBM · OpenCV · MediaPipe |
| **Simulation & 3D** | SUMO/TraCI · Unity · Three.js |
| **Web & APIs** | Next.js · React · FastAPI · Flask · Laravel · Streamlit |
| **Data** | PostgreSQL · MySQL · SQLite · Supabase · Databricks · Power BI |
| **Cloud & DevOps** | AWS (CDK) · Google Cloud · Oracle Cloud · Vercel · Netlify · Git/GitHub |
| **Hardware** | ESP8266 · sensors · MQTT |

**Certifications:** Google Cloud · Oracle Cloud Infrastructure · Power BI · Data Science · Machine Learning · Applied Artificial Intelligence

---

### Currently

- Taking Croquis' 3D reconstruction to Unity with CESVI's experts
- Validating the PMS sargassum simulation against real observations for SEMAR
- Turning AgentBuyer into a production-grade project
- Training for ICPC (C++) · Codeforces: [renec01](https://codeforces.com/profile/renec01)

<p align="center"><sub>Toluca, México · Open to software engineering internships</sub></p>
