<p align="center"><img src="assets/banner.svg" alt="Nikolai Aminov — support engineer, AI automation" width="100%"></p>

<p align="center">
  I automate support routine with LLM agents and keep people for the cases that need them.<br>
  <sub>Support engineer at a VPS/VPN hosting company · information security student · Tbilisi, Georgia · remote</sub>
</p>

<p align="center">
  <a href="https://sv1ntuz.github.io"><img src="https://img.shields.io/badge/Website-sv1ntuz.github.io-b3207a?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <img src="https://img.shields.io/badge/Open_to-remote_work-34C759?style=for-the-badge">
  <a href="https://cert.efset.org/bWBvWC"><img src="https://img.shields.io/badge/English-B2_(EF_SET_56)-1f6feb?style=for-the-badge"></a>
  <img src="https://img.shields.io/badge/Russian-native-555?style=for-the-badge">
</p>

### About
- **Now:** support engineer at a hosting company. Tickets and billing (WHMCS), read-only diagnostics in OpenStack,
  VPN protocols (WireGuard / AmneziaWG / XRay), checking whether an IP is blocked, escalations to sysadmins.
- **What I built there:** an LLM-agent workflow that works the ticket queue. It drafts replies, checks facts read-only,
  and runs at most one action per ticket behind hard limits: ownership checks, money caps, no double actions,
  no answering over a colleague. 1000+ tickets went through it.
- **How I work:** I pair with AI. I write the task, the rules and the limits, test on real data, and build the code
  together with Claude Code. I'm honest about my level: strong in support and automation, still growing as a Linux admin.
- **Looking for:** remote roles in AI automation / LLM ops, or technical support (L1–L2) with room to grow
  into DevOps or security. Flexible hours preferred (I finish college in 2027).

### How my support automation works

```mermaid
flowchart LR
  T[Ticket] --> L[LLM: draft reply<br/>+ proposed action]
  L --> G{Guardrails<br/>plain code}
  G -->|allowed| X[Send reply / run one action]
  G -->|risky| H[Hand to a human]
  G -->|broken rule| R[Reject + log reason]
```
<sub>Whose ticket it is, money caps, price list, no double actions, prompt-injection checks. The model never has the last word.</sub>

### Projects

<table>
<tr>
<td width="50%" valign="top">

**🛡️ [support-agent-guardrails](https://github.com/sv1ntuz/support-agent-guardrails)**<br>
Runnable version of my support automation: the LLM writes the reply and proposes an action, plain code decides
whether it happens. Prompt-injection, idempotency, money limits, unit tests. No keys needed for the demo.<br>
<a href="https://github.com/sv1ntuz/support-agent-guardrails/actions"><img src="https://github.com/sv1ntuz/support-agent-guardrails/actions/workflows/test.yml/badge.svg"></a><br>
<sub>Python · Claude API (structured output) · stdlib only</sub>

</td>
<td width="50%" valign="top">

**● [Dot](https://github.com/sv1ntuz/dot)**<br>
My own OS in Rust for the Nothing Phone (3a): kernel, processes, a compositor with a glass UI, 120 Hz animations,
built-in apps. Boots from RAM, nothing is flashed.<br>
<sub>Rust no_std · AArch64 · bare metal</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**🚆 [yar-train-sim](https://github.com/sv1ntuz/yar-train-sim)**<br>
2D commuter-train simulator: physics, autopilot, onboard passenger-information screens.<br>
<sub>Rust · macroquad</sub>

</td>
<td width="50%" valign="top">

**🧪 In progress (private for now)**<br>
Political simulator on a 3D globe (Rust + wgpu), a draft of a censorship-resistant VPN protocol,
a browser extension for daily practice tracking.

</td>
</tr>
</table>

### Tools
<p>
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white">
  <img src="https://img.shields.io/badge/MCP-1f1f1f?style=flat-square">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img src="https://img.shields.io/badge/systemd-30D475?style=flat-square">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white">
  <img src="https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white">
  <img src="https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white">
  <img src="https://img.shields.io/badge/WHMCS-0B5CAD?style=flat-square">
  <img src="https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
</p>

### Contact
**Website:** [sv1ntuz.github.io](https://sv1ntuz.github.io) · open an [issue](https://github.com/sv1ntuz/sv1ntuz/issues/new) or use the contacts from my application.

<details><summary>По-русски</summary>

Инженер поддержки в VPS/VPN-хостинге, живу в Тбилиси, работаю удалённо. Сделал LLM-агента, который разбирает очередь
тикетов: пишет черновики, проверяет факты только чтением и выполняет не больше одного действия на тикет с жёсткими
ограничителями (чей тикет, лимиты по деньгам, защита от повторов). Через него прошло больше 1000 тикетов.
Ищу удалённую работу в ИИ-автоматизации / LLM ops или в техподдержке (L1–L2) с ростом в DevOps / безопасность,
лучше с гибким графиком. Английский B2 (EF SET 56). Сайт: [sv1ntuz.github.io](https://sv1ntuz.github.io).
</details>
