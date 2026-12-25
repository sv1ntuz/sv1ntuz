<p align="center"><img src="assets/banner.svg" alt="Nikolai Aminov — tech support engineer" width="100%"></p>

<p align="center">
  Tech support engineer (L1 / L1.5): VPN, blocks, diagnostics. I use Claude every day and I'm always glad to learn.<br>
  <sub>VPS/VPN hosting company · information security student · Russia → Georgia (summer 2027) · remote</sub>
</p>

<p align="center">
  <a href="https://sv1ntuz.github.io"><img src="https://img.shields.io/badge/Website-sv1ntuz.github.io-b3207a?style=for-the-badge&logo=githubpages&logoColor=white"></a>
  <img src="https://img.shields.io/badge/Open_to-remote_work-34C759?style=for-the-badge">
  <a href="https://cert.efset.org/bWBvWC"><img src="https://img.shields.io/badge/English-B2_(EF_SET_56)-1f6feb?style=for-the-badge"></a>
  <img src="https://img.shields.io/badge/Russian-native-555?style=for-the-badge">
</p>

### About
- **Now:** tech support at a VPS/VPN hosting company since April 2026; complex tickets (L1.5) since November.
  Connection problems with AmneziaWG, WireGuard, XRay (VLESS/Reality) and OpenVPN: DPI blocks, slow speed,
  unreachable servers. I collect diagnostics (ping, traceroute, mtr, dig, configs, logs) and hand sysadmins a
  localized problem. WHMCS by procedure, basic VM operations in OpenStack CLI.
- **My initiatives:** built the customer knowledge base wiki.amnezia.host from scratch; made a Telegram bot for
  customer requests (Python, aiogram 3, WHMCS); took part in investigating an attack on our web billing.
- **How I work:** openly with AI. Claude helps me read logs and configs, draft guides and write code;
  I understand each step and check the result myself.
- **My level, honestly:** strong in VPN and blocks; Linux and networking at a beginner level, growing.
- **Looking for:** remote tech support where I can take on infrastructure tasks, with a mentor and a clear plan.
  Goal for 6–12 months: junior DevOps / Linux admin or SOC analyst. Flexible hours (college until 2027).

### Demo: how an LLM can draft support replies safely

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
Demo I built with Claude Code: the LLM writes the reply and proposes an action, plain code decides
whether it happens. Prompt-injection, idempotency, money limits, unit tests. No keys needed for the demo.<br>
<a href="https://github.com/sv1ntuz/support-agent-guardrails/actions"><img src="https://github.com/sv1ntuz/support-agent-guardrails/actions/workflows/test.yml/badge.svg"></a><br>
<sub>Python · Claude API (structured output) · stdlib only</sub>

</td>
<td width="50%" valign="top">

**● [Dot](https://github.com/sv1ntuz/dot)**<br>
Hobby OS in Rust for the Nothing Phone (3a), written together with Claude: kernel, processes, a compositor with a glass UI, 120 Hz animations,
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
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/Rust-000?style=flat-square&logo=rust">
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
  <img src="https://img.shields.io/badge/WireGuard-88171A?style=flat-square&logo=wireguard&logoColor=white">
  <img src="https://img.shields.io/badge/OpenStack-ED1944?style=flat-square&logo=openstack&logoColor=white">
  <img src="https://img.shields.io/badge/WHMCS-0B5CAD?style=flat-square">
  <img src="https://img.shields.io/badge/Telegram_Bot_API-26A5E4?style=flat-square&logo=telegram&logoColor=white">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
</p>

### Contact
**Website:** [sv1ntuz.github.io](https://sv1ntuz.github.io) · open an [issue](https://github.com/sv1ntuz/sv1ntuz/issues/new) or use the contacts from my application.

<details><summary>По-русски</summary>

Инженер техподдержки в VPS/VPN-хостинге: с апреля 2026, с ноября веду сложные обращения (L1.5). Хорошо разбираюсь
в VPN-протоколах и блокировках, собираю диагностику для сисадминов, работаю в WHMCS и OpenStack CLI (базово).
С нуля сделал клиентскую базу знаний wiki.amnezia.host и Telegram-бота для обращений, участвовал в разборе атаки на биллинг.
Открыто работаю с Claude и проверяю результат сам. Linux и сети — начальный уровень, всегда рад учиться новому.
Ищу удалённую техподдержку с инфраструктурными задачами и наставником; цель — junior DevOps / Linux-админ или SOC.
Летом 2027 переезжаю в Грузию. Английский B2 (EF SET 56). Сайт: [sv1ntuz.github.io](https://sv1ntuz.github.io).
</details>
