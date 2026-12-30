<h1 align="center">José Carlos González Herrera</h1>
<h3 align="center">I build software, then I try to break it.</h3>
<p align="center">
  <b>Full stack developer with hands-on cybersecurity experience</b><br/>
  Gran Canaria, Spain 🇮🇨
</p>

<p align="center">
  <img src="banner.webp" width="800" alt=""/>
</p>

<p align="center">
  <a href="https://jose-glez.vercel.app/?lang=en"><img src="https://img.shields.io/badge/Portfolio-2F81F7?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/joseglezherrera/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"/></a>
  <a href="https://jose-glez.vercel.app/cv-jose-carlos-gonzalez-en.pdf"><img src="https://img.shields.io/badge/CV-PDF-444C56?style=for-the-badge" alt="CV (PDF)"/></a>
  <a href="mailto:jose.gonzalezh@protonmail.com"><img src="https://img.shields.io/badge/Email-6D4AFF?style=for-the-badge&logo=protonmail&logoColor=white" alt="Email"/></a>
</p>

## About me

I'm a full stack developer at [INEXA](https://www.inexa.es), an engineering company in Gran Canaria. I work on [FSP](https://www.inexaqua.es/?lang=en#servicio-de-campo), its AI-based platform for managing construction sites, and coordinate the team's technical work. Before that, I triaged alerts and hardened endpoints at an Irish managed service provider.

Each side makes me better at the other: I build with an attacker's questions in mind, and I audit knowing how software gets written under a deadline.

- **Side project in production:** [Pedidos Merca](https://github.com/JoseGlezHerrera/pedidos-merca/blob/main/README.en.md), used every day by a wholesale market stall in Gran Canaria.
- **Also building:** [Cuadre](https://github.com/JoseGlezHerrera/cuadre/blob/main/README.en.md), a privacy-first personal finance app I'm preparing for Google Play, and [Dentro](https://github.com/JoseGlezHerrera/Dentro/tree/main/phase0), an early experiment that turns a phone video of a place into a 3D scene you can walk through.
- **Languages:** Spanish (native), English (B2).

## Featured work

<table>
<tr>
<td width="50%" valign="top">

### 🍅 [Pedidos Merca](https://github.com/JoseGlezHerrera/pedidos-merca/blob/main/README.en.md)
**In production, used daily** · case study, private code

Turns free-form WhatsApp orders, written in real Canarian Spanish, into reviewed orders and printable invoices. It runs on a 1 GB VM.

Testing the parser against real orders cut recognition failures by **60%**. The case study covers six production problems, including a bot that said "connected" and had been deaf for three weeks.

`Node.js` `Express` `SQLite` `Podman` `Playwright`

</td>
<td width="50%" valign="top">

### 💶 [Cuadre](https://github.com/JoseGlezHerrera/cuadre/blob/main/README.en.md)
**[Try it in the browser](https://joseglezherrera.github.io/cuadre/app/)** · Android app coming to Google Play

Reads the statements you export from your banks and broker, then shows what you have left each month, how your portfolio is doing and an estimate of your Spanish tax on savings.

No account and no server: your transactions never leave the phone. Every imported file is treated as untrusted input. **419 unit tests.**

`TypeScript` `Vue 3` `Capacitor` `Java` `Playwright`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔎 [ReconForge](https://github.com/JoseGlezHerrera/reconforge)
**Open source, MIT** · [demo in my portfolio](https://jose-glez.vercel.app/?lang=en)

Passive security assessment of a domain or IP. Six modules run in parallel (subdomains, DNS, TLS, HTTP headers, WHOIS and IP reputation) and produce an A–F grade and a PDF report.

No port scanning or intrusive probing. 43 tests, with every external call mocked.

`Python` `FastAPI` `React` `Docker`

</td>
<td width="50%" valign="top">

### ☕ [PikUp](https://github.com/JoseGlezHerrera/PikUp)
**Final degree project** · open source, MIT

Ordering system for school cafeterias: students order and pay from an Android app, staff prepare the order, and its status updates in real time.

Card payments with Stripe, separate data for each school, rotating refresh tokens and an audit trail. 115 tests.

`C#` `.NET MAUI` `ASP.NET Core` `SQL Server` `SignalR`

</td>
</tr>
</table>

**Also worth a look**

- ⌚ [**MapsAwake**](https://github.com/JoseGlezHerrera/MapsAwake) (Kotlin, Wear OS): keeps a Galaxy Watch screen on only while Google Maps is open. Samsung forces a hidden 7-second timeout when you lower your wrist; the README explains how I found it and got around it.
- 🍽️ **Comandas Pro** (Flutter, Supabase, private code): restaurant orders synced between dining room and kitchen in real time, with each restaurant's data isolated.
- 🕵️ [**Corrosive's Rage**](https://github.com/JoseGlezHerrera/corrosive_rage) (Python): modular OSINT framework with a command line, a desktop interface and PDF reports.

## Experience

- **Full Stack Developer (incoming Tech Lead), INEXA Aqua Services** (Gran Canaria, Spain) · Sep 2026 – Present<br/>Backend and frontend development of [FSP](https://www.inexaqua.es/?lang=en#servicio-de-campo), which brings a construction site's progress, attendance, safety and costs together in one place. I also maintain the corporate website, review the team's pull requests and coordinate its technical work.<br/>`Python` `FastAPI` `PostgreSQL` `Vue` `TypeScript`
- **Cybersecurity Intern, FutureRange** (Ireland) · Feb – May 2026<br/>Alert triage with Huntress alongside a 24/7 SOC, Zero Trust policies with ThreatLocker, and endpoint hardening for healthcare, legal and finance clients.
- **Software Development Intern, Oper Canarios** (Spain) · May – Jun 2025<br/>Migrated a business management system to hexagonal architecture in C#.
- **IT Service Technician, FutureRange** (Ireland) · Apr – May 2024<br/>First- and second-line support, server and backup monitoring, and fixes with PowerShell.

**Education:** Multiplatform App Development (CFGS DAM, 2024–2026) and Computer Systems & Networks (CFGM SMR, 2022–2024), both completed while working full-time.

## Tech

- **Languages:** C#, TypeScript, JavaScript, Python, Kotlin, Java, SQL, Bash, PowerShell
- **Apps & web:** .NET MAUI, Flutter, Capacitor, Vue, React, Next.js
- **Backend:** ASP.NET Core, Node.js, Express, FastAPI
- **Data:** SQL Server, PostgreSQL, Supabase, SQLite, MySQL
- **Infrastructure:** Linux, Docker, Podman, Proxmox, Azure, GitHub Actions
- **Testing:** Playwright, Vitest, xUnit, pytest
- **Security:** Huntress (MDR), ThreatLocker (Zero Trust), Kaseya VSA, Datto EDR, Bitdefender, IT Glue
- **Also used:** Spring, PHP, Oracle, MariaDB, Arduino

---

<p align="center">
  Questions about a project, or want to see the private code? Write to me at <a href="mailto:jose.gonzalezh@protonmail.com">jose.gonzalezh@protonmail.com</a>.
</p>
