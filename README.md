<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0a1628&height=140&section=header&text=Eric%20(Guojie)%20Li&fontSize=38&fontColor=ffffff&fontAlignY=60&desc=Senior%20%2F%20Staff%20Backend%20Engineer%20%E2%80%94%20Go%20%C2%B7%20C%2FC%2B%2B%20%C2%B7%20Python%20%C2%B7%20Real-Time%20Systems%20%C2%B7%20Distributed%20Backends&descAlignY=80&descSize=12&animation=fadeIn">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0a1628&height=140&section=header&text=Eric%20(Guojie)%20Li&fontSize=38&fontColor=ffffff&fontAlignY=60&desc=Senior%20%2F%20Staff%20Backend%20Engineer%20%E2%80%94%20Go%20%C2%B7%20C%2FC%2B%2B%20%C2%B7%20Python%20%C2%B7%20Real-Time%20Systems%20%C2%B7%20Distributed%20Backends&descAlignY=80&descSize=12&animation=fadeIn" alt="Eric (Guojie) Li — Senior / Staff Backend Engineer" />
</picture>

</div>

<br/>

I’m a backend engineer with 10+ years of experience. In China, I led server-side engineering on an online casual game and a blockchain game platform. I designed from scratch a horizontally scalable Go backend for the casual game, which served 50,000+ concurrent players. At the blockchain game platform, I built the Go login and payment SDK services used by partner game companies.
At **7K7K**, I was one of three server engineers on *Starlight Legend*. I designed its C++ service for cross-server combat and social features. I am a credited developer of [zinx](https://github.com/aceld/zinx), a Go networking framework. In 2023 I also built a zinx-based metaverse prototype (10,000 players in one scene, simulator-tested) and an AI interactive-fiction prototype that used LLM APIs.

<br/>

---

## 📊 Backend Engineering at a Glance

<table>
  <thead>
    <tr>
      <th align="left" width="23%">Experience</th>
      <th align="left">My work and the scale of the project</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Backend engineering</td>
      <td><strong>10+ years</strong> building backend systems.</td>
    </tr>
    <tr>
      <td>Online casual game</td>
      <td>I designed the horizontally scalable backend in Go from scratch. A load-aware gateway assigned players to game servers, so we could scale horizontally by adding game servers without downtime. In load tests, one server handled <strong>50,000 concurrent simulated player connections</strong>. In production, <strong>more than 50,000 players were online at the same time across two servers</strong>. The game reached <strong>10 million registered players</strong> overall.</td>
    </tr>
    <tr>
      <td>Starlight Legend<br/>(mobile MMORPG)</td>
      <td>I was <strong>one of three server engineers</strong>. The game averaged <strong>RMB 20 million in monthly revenue</strong> across five Asian markets.</td>
    </tr>
  </tbody>
</table>

<br/>

---

## 🗺️ Architecture Portfolio

> System designs from production work, plus one load-tested prototype.

<br/>

<div align="center">

<table>
  <tr>
    <td align="center" width="480">
      <img src="./assets/Blockchain.png" width="440" alt="Blockchain Game Platform — Hybrid Settlement Architecture"/>
      <br/><br/>
      <b>Blockchain Game Platform — Hybrid Settlement Architecture</b>
      <br/>
      <sub>Login and payment SDKs for partner games · Player-to-player item trades off-chain · Top-ups and platform purchases on-chain &nbsp;|&nbsp; Go · Ethereum</sub>
      <br/>
    </td>
    <td align="center" width="480">
      <img src="./assets/10000.png" width="440" alt="10,000 Players on One Screen — Lockstep Sync with Redis Tree Broadcast"/>
      <br/><br/>
      <b>10,000 Players on One Screen — Prototype</b>
      <br/>
      <sub>Load test: 10,000 simulated clients, each sending input every 30 ms · Server tick: 10 ms · Redis tree broadcast: root → leaf nodes; clients subscribe to a leaf after token auth &nbsp;|&nbsp; Go (zinx) · Redis</sub>
      <br/>
    </td>
  </tr>
  <tr>
    <td align="center" width="480">
      <img src="./assets/CasualGame.png" width="440" alt="Horizontally Scalable Casual Game Server — 4-Tier Architecture"/>
      <br/><br/>
      <b>Horizontally Scalable Casual Game Server</b>
      <br/>
      <sub>Load-aware gateway · Horizontally scalable game servers · Redis-backed rankings within Global Server &nbsp;|&nbsp; Over 50,000 concurrent players across two servers in production &nbsp;|&nbsp; Go · Redis</sub>
    </td>
    <td align="center" width="480">
      <img src="./assets/MMORPG.png" width="440" alt="MMORPG Distributed Scene-Server Architecture"/>
      <br/><br/>
      <b>MMORPG Distributed Scene-Server Architecture</b>
      <br/>
      <sub>Multi-zone scene servers · Cross-server Global Service (IPC) · Per-zone DB sharding &nbsp;|&nbsp; C++ · MySQL</sub>
    </td>
  </tr>
</table>

</div>

<br/>

---

## 🛠️ Tech Stack

**Languages & Frameworks**
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat-square&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnu-bash&logoColor=white)

**Cloud & Infrastructure**
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![CDK](https://img.shields.io/badge/CDK-FF9900?style=flat-square&logo=amazon-aws&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square&logo=aws-lambda&logoColor=white)
![Step Functions](https://img.shields.io/badge/Step_Functions-FF4F8B?style=flat-square&logo=amazon-aws&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Databases**
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=flat-square&logo=mongodb&logoColor=white)

**Domains**
![Ethereum](https://img.shields.io/badge/Ethereum-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)
![LLM APIs](https://img.shields.io/badge/LLM_APIs-GPT--3.5_·_Claude-6b7280?style=flat-square)
![Saviynt](https://img.shields.io/badge/Saviynt_·_Preliminary_Research-0066ff?style=flat-square)

<br/>

---

## 💼 Experience

<details>
<summary><b>Systems Engineer</b> — Kyoka, Yokohama &nbsp;·&nbsp; <code>Jul 2024 – present (scheduled to end 31 Dec 2026)</code></summary>

- **Shimizu Corp / Identity Management** &nbsp;`Sep 2025 – present (scheduled to end 31 Dec 2026)`

  Designed and implemented Python data processing on AWS Lambda. Orchestrated the processing stages with AWS Step Functions and provisioned the infrastructure with AWS CDK. Owned data-pipeline delivery from requirements to deployment. Conducted preliminary research on Saviynt.

  `Python` `TypeScript` `AWS CDK` `Step Functions` `Lambda`

- **7-Eleven Japan AI Ordering System** &nbsp;`Jul 2024 – Aug 2025`

  Continued development of the Python data pipelines powering a nationwide AI supply-chain platform deployed across 21,000+ stores.

  `Python` `VBA` `Bash`

</details>

<details>
<summary><b>Lead Game Server Engineer</b> — Hangzhou Qingyu Technology &nbsp;·&nbsp; <code>Jul 2023 – Feb 2024</code></summary>

- **CUCKOO Blockchain Game Platform**

  Built the Go backend behind CUCKOO’s login and payment SDKs for partner game companies, including the REST API, business logic and database design. Player-to-player item trades were processed off-chain for throughput. Top-ups and platform-item purchases settled on-chain through smart-contract calls.

  `Go` `Node.js` `Ethereum` `Redis` `MongoDB` `MySQL`

- **Fuss of Three Kingdoms**

  Client-computed / server-validated combat: Lua server issues random seeds → client runs the battle simulation → Node.js validator replays it server-side to detect cheating.

  `Go` `Lua (skynet)` `Node.js`

</details>

<details>
<summary><b>Senior Game Server Engineer</b> — Shenlanmengtu, Hangzhou &nbsp;·&nbsp; <code>Apr 2023 – Jun 2023</code></summary>

- **Metaverse prototype (zinx-based)**

  Took over the server side of a zinx-based metaverse prototype and fixed its latency and duplicate-login problems. Target: 10,000 players in a single scene. A simulator test at that scale passed.

  `Go (zinx)`

- **AI interactive-fiction prototype**

  Built the prototype in Python and Gradio, mostly on self-hosted models plus the GPT-3.5 Turbo and Claude APIs, queuing user requests in Redis. It had a story-template editor for designers, a web chat for players, and prompts that summarise long- and short-term memory.

  `Python` `Gradio` `Redis` `LLM APIs`

</details>

<details>
<summary><b>Lead Game Server Engineer</b> — Hangzhou Quweiyou Network Technology &nbsp;·&nbsp; <code>Sep 2021 – Mar 2023</code></summary>

- **HeHe Restaurant (Casual Online Game)**

  Designed and implemented the distributed backend in Go. A load-aware gateway assigned players to horizontally scalable game servers. On repeat login, the Global Server instructed the previous game server to end the active session and allowed the new login only after that session ended. It also coordinated game nodes and hosted a Redis-backed ranking module. The Platform Server handled SDK integration and GM commands, and the Log Server processed game logs in MySQL. A Redis-based player storage layer reduced login latency.

  In load tests that simulated player actions, one game server handled **50,000 concurrent connections**. In production, **more than 50,000 players were online at once across two game servers**. The game reached **10 million registered players** overall.

  `Go` `Redis` `Bash`

</details>

<details>
<summary><b>IT Engineer</b> — WISDOM JAPAN, Yokohama &nbsp;·&nbsp; <code>Jul 2018 – Jun 2021</code></summary>

- **7-Eleven Japan AI Ordering System**

  Built the core module that processed **2+ TB of daily sales data** from 21,000 stores across Japan.

  `Python` `pandas` `pytest`

- **Nikkei QUICK Stock Page Migration**

  Learned React and wrote most of the code for the Nikkei QUICK stock page migration. The project took three months, compared with the client's estimate of one year.

  `React` `Node.js`

</details>

<details>
<summary><b>Freelance Work and Independent Travel</b> &nbsp;·&nbsp; <code>Jul 2017 – Jun 2018</code></summary>

- **Freelance C development**

  Optimized C code for a client through Upwork.

- **Independent travel** — 12 countries, 5 continents

  Travelled through New Zealand, Chile, the United States, Iceland, Norway, Greece, Bulgaria, the Czech Republic, France, Spain, Morocco, and Italy.

  After the trip, I spent two months studying Japanese before moving to Japan in 2018.

  `Japanese (self-study)`

</details>

<details>
<summary><b>C++ Game Server Engineer</b> — 7K7K, Beijing &nbsp;·&nbsp; <code>Jul 2014 – Jun 2017</code></summary>

- **Starlight Legend (mobile MMORPG)** &nbsp;— [gameplay video ↗](https://youtu.be/Q-OZdoF_VGA)

  One of three server engineers on this MMORPG, which generated **RMB 20 million in average monthly revenue** across five Asian markets. Designed the cross-server Global Service (shared-memory IPC). Owned most gameplay systems: event engine (hot-reload, refactored from one event per type / day-precision to multiple concurrent events at second-precision), skills, guilds, arena, NPC AI, shop, and leaderboards.

  `C++` `MySQL` `Bash`

</details>

<br/>

---

## 🚀 Open Source

[![zinx](https://github-stats-extended.vercel.app/api/pin/?username=aceld&repo=zinx&theme=default&border_color=e5e5e5&title_color=0066ff&icon_color=0066ff)](https://github.com/aceld/zinx)
&nbsp;&nbsp;
[![AIGC-RPG-DEMO](https://github-stats-extended.vercel.app/api/pin/?username=LI-GUOJIE&repo=AIGC-RPG-DEMO&theme=default&border_color=e5e5e5&title_color=0066ff&icon_color=0066ff)](https://github.com/LI-GUOJIE/AIGC-RPG-DEMO)

**zinx — Credited developer** &nbsp;·&nbsp; [PR #231](https://github.com/aceld/zinx/pull/231) (merged): Added an optional mode to the message dispatcher that assigns a dedicated worker to each connection. &nbsp;`★ 7.8k` &nbsp;`1.3k forks`

**AIGC-RPG-DEMO** &nbsp;·&nbsp; Text-based RPG powered by generative AI, built to run on Google Colab. An experiment in LLM-driven game narrative.

<br/>

---

## 🎓 Education & Misc

- 🎓 **B.Eng.** Electronic Information Technology and Instrumentation — Hangzhou Dianzi University Information Engineering College &nbsp;`2009–2013`
- 📜 Coursera Machine Learning & Deep Learning — [certificate ↗](https://coursera.org/account/accomplishments/certificate/CAT492NCEP52)
- 🏆 Outstanding Employee Award — 7K7K &nbsp;`Jan 2017`
- 🥈 2nd Prize, Zhejiang Provincial University Physics Competition &nbsp;`Jan 2011`

<br/>

---

## 🌍 Languages

🇨🇳 **Chinese** — Native &nbsp;&nbsp;|&nbsp;&nbsp; 🇯🇵 **Japanese** — JLPT N1 (5+ years in Japan) &nbsp;&nbsp;|&nbsp;&nbsp; 🇬🇧 **English** — Approx. CEFR B1+, strong reading

<br/>

---

## 📬 Get in Touch

<div align="center">

[![Email](https://img.shields.io/badge/imliguojie@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:imliguojie@gmail.com)
&nbsp;
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/eric-guojie-li)
&nbsp;
[![GitHub](https://img.shields.io/badge/LI--GUOJIE-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/LI-GUOJIE)

</div>

<br/>

<div align="center">
<sub><i>Open to international relocation with visa sponsorship.</i></sub>
<br/><br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://capsule-render.vercel.app/api?type=waving&color=0a1628&height=80&section=footer">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0a1628&height=80&section=footer" alt="footer" />
</picture>
</div>