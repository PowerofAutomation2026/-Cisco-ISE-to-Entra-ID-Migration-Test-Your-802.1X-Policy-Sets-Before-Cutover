<div align="center">

<img src="docs/media/banner.png" alt="Migration Day Rehearsal: find out who gets locked out before you move Cisco ISE to Microsoft Entra ID" width="100%">

# Cisco ISE to Entra ID Migration: Test Your 802.1X Policy Sets Before Cutover

<img alt="Cisco: ISE" src="https://img.shields.io/badge/Cisco-ISE-1BA0D7?style=for-the-badge&logo=cisco">
<img alt="Microsoft: Entra ID" src="https://img.shields.io/badge/Microsoft-Entra%20ID-0078D4?style=for-the-badge">
<img alt="Power Platform: Code App" src="https://img.shields.io/badge/Power%20Platform-Code%20App-742774?style=for-the-badge">
<img alt="TypeScript: React" src="https://img.shields.io/badge/TypeScript-React-3178C6?style=for-the-badge&logo=typescript">
<img alt="Tests: 189 passing" src="https://img.shields.io/badge/Tests-189%20passing-2EA44F?style=for-the-badge">

**[▶️ Watch the demo](docs/media/migration-day-rehearsal.mp4)** &nbsp;·&nbsp; **[⚡ Try it](#-try-it-in-2-minutes-no-cloud-account)** &nbsp;·&nbsp; **[🚀 Deploy](#-deploy-it-to-a-new-power-platform-environment-windows)** &nbsp;·&nbsp; **[❓ Q&A](#-qa)** &nbsp;·&nbsp; **[📖 Reference](docs/REFERENCE.md)**

</div>

> **By 6 PM, 135 people were locked out. Then I scanned again and it was zero.**
> No outage and no angry calls, because the whole migration day was a rehearsal.

<div align="center">
<a href="docs/media/migration-day-rehearsal.mp4"><img src="docs/media/demo.gif" alt="Demo: scan, rehearse, fix, scan again" width="88%"></a>
<br><sub>The company and its people are simulated. Click for the 2-minute video with voice.</sub>
</div>

## 🚪 The idea in one minute

Cisco ISE is the **doorman** of a company network. Active Directory is the **old guest list**. Microsoft Entra ID is the **new one**.

This tool reads the doorman's rules and the recent logins, then replays those logins **as if you had already swapped the lists**. You see who would be turned away, why, and how to fix it.

<table>
<tr><th width="50%">Before the fixes: 135 blocked</th><th width="50%">After the fixes: 0 blocked</th></tr>
<tr><td><img src="docs/media/rehearse.png" alt="135 blocked"></td><td><img src="docs/media/ready.png" alt="0 blocked"></td></tr>
</table>

## 💥 Why "just point ISE at Entra" goes wrong

| What you have today | What happens with Entra ID |
| --- | --- |
| PEAP with MSCHAPv2 passwords | Entra ID cannot check that password method. The usual way out is certificates with EAP-TLS |
| EAP-TTLS with PAP | Can work through REST ID, but it uses ROPC, which is not compatible with MFA |
| User certificates (EAP-TLS) | To look up Entra groups, ISE needs the UPN in the certificate and ISE 3.2 or later |
| Computer rules | Device group lookups need ISE 3.4 patch 4 or 3.5 |
| AD groups in your rules | Missing in the cloud, or a group with the same name and different members |

<sub>Source: <a href="https://community.cisco.com/t5/security-knowledge-base/cisco-ise-with-microsoft-active-directory-entra-id-and-intune/ta-p/4763635">Cisco Community guide to ISE with AD, Entra ID and Intune</a></sub>

## ✨ Features

<table>
<tr>
<td width="50%" valign="top"><h3>🎬 Rehearse</h3>Play migration day hour by hour: who gets on, who is blocked, and why.</td>
<td width="50%" valign="top"><h3>🛠️ Fix list</h3>Every broken cause, rule and group gets an owner, a due date and a status.</td>
</tr>
<tr>
<td valign="top"><h3>💬 Warn people</h3>Plain-English Teams messages. Dry run by default, with a pilot limit.</td>
<td valign="top"><h3>✅ Go / no-go</h3>A manager approves. Locked until the rehearsal is clean, the scan is fresh and a rollback plan is written.</td>
</tr>
<tr>
<td valign="top"><h3>📊 Dashboard and reports</h3>Progress, readiness trend, and weekly, completion and audit reports.</td>
<td valign="top"><h3>🧪 Policy lab</h3>Try a rule change and see which logins would differ. Nothing is written to ISE.</td>
</tr>
<tr>
<td valign="top"><h3>🏠 ISE lab on your PC</h3>A look-alike ISE server, so you can test the full chain without owning Cisco ISE.</td>
<td valign="top"><h3>🔁 Migrate <sub>off by default, lab only</sub></h3>Shadow test, pilot, switch, watch and undo.</td>
</tr>
</table>

<details>
<summary><b>📸 More screenshots</b></summary>
<br>

| Dashboard | Fix list |
| --- | --- |
| ![Dashboard](docs/media/dashboard.png) | ![Fix list](docs/media/fix-list.png) |
| **Warn people** | **Go / no-go** |
| ![Warn people](docs/media/warn.png) | ![Go or no-go](docs/media/go-no-go.png) |

</details>

## 🧠 Under the hood

```mermaid
flowchart LR
  A["Power Apps<br/>React + TypeScript"] <--> D[("Dataverse<br/>25 tables, 4 roles")]
  D <--> F["Power Automate<br/>12 cloud flows"]
  F --> G["On-premises<br/>data gateway"]
  G -->|"GET only"| I["Cisco ISE<br/>or the lab look-alike"]
  F -->|"read only"| E["Microsoft Graph<br/>Entra ID"]
  F -.->|"secret"| K["Azure Key Vault"]
  F -.->|"optional"| T["Teams and Approvals"]
  classDef pink fill:#d10f58,stroke:#d10f58,color:#ffffff
  classDef navy fill:#0b1f4b,stroke:#5b78c7,color:#ffffff
  class A,I pink
  class D,F,G,E,K,T navy
```

**Design choices**

- 🔒 **Reading and changing are separate.** The read connector has only GET calls. The change connector belongs to the optional Migrate module.
- 👥 **Nobody approves their own request.**
- 🚨 **New blockers cancel the approval.** If a later scan finds a new problem, the go is taken back.
- ♻️ **Scripts you can run twice.** They check what exists first, and `-WhatIf` shows the plan without changing anything.

## ⚡ Try it in 2 minutes, no cloud account

You need [Node.js](https://nodejs.org) 22.18 or later.

```
npm start
```

Open http://127.0.0.1:4747 and press **Scan now**. Everything is simulated on your own machine.
Even quicker: download the project and open `demo/index.html` in a browser.

## 🚀 Deploy it to a new Power Platform environment (Windows)

Use a **test** environment first. Copy each block into PowerShell 7.

**1. Install the tools once, then open a new PowerShell 7 window**

```powershell
winget install Microsoft.PowerShell
winget install Microsoft.PowerAppsCLI
winget install Microsoft.AzureCLI
winget install OpenJS.NodeJS.LTS
```

**2. Go to the folder where you unpacked the project and deploy**

```powershell
cd C:\migration-rehearsal
Get-ChildItem -Recurse -Filter *.ps1 | Unblock-File
Set-ExecutionPolicy Bypass -Scope Process -Force
.\deploy\deploy.ps1 -Lab
```

It asks for your environment ID ([admin center](https://admin.powerplatform.microsoft.com) > Environments > your environment).

**3. Set up the lab**

```powershell
.\deploy\lab.ps1 -Setup
```

It lists what it will create in your test tenant and waits for your `yes`.

**4. Two things by hand**

- Install the [on-premises data gateway](https://aka.ms/on-premises-data-gateway-installer) in standard mode, with the same account.
- Run `npm run lab` in a second window. Then make the **CiscoISERead** connection: type Basic, user `mdr-lab-read`, password from `.\deploy\lab.ps1 -Password Read`, and your gateway.

**5. Finish and test**

```powershell
.\deploy\lab.ps1 -Setup
.\deploy\lab.ps1 -Check
```

Then open the app. If a scan fails, run `.\deploy\lab.ps1 -Repair`. [LAB.md](LAB.md) has every step and what you should see. For a real ISE, see [the reference](docs/REFERENCE.md#deploy).

## ❓ Q&A

<details>
<summary><b>Does it change my Cisco ISE?</b></summary>
<br>

Not unless you switch on the Migrate module, which is off by default. Without it, the solution only reads.

</details>

<details>
<summary><b>Does it change Entra ID?</b></summary>
<br>

The solution never writes to it. The separate lab setup script creates test users, groups and apps in your test tenant after you type `yes`, and `-Cleanup` removes them.

</details>

<details>
<summary><b>Do I need Cisco ISE to try it?</b></summary>
<br>

No. Use the simulator, or the look-alike lab on your PC.

</details>

<details>
<summary><b>Will people get messages by accident?</b></summary>
<br>

Sending is off after deployment. An admin has to turn it on.

</details>

<details>
<summary><b>What can block people after a move to Entra ID?</b></summary>
<br>

The rehearsal looks for missing or look-alike groups, missing users and computers, certificates with no sign-in name, password methods Entra cannot check, and ISE versions that cannot look up computers.

</details>

<details>
<summary><b>Can I use it in production today?</b></summary>
<br>

Treat it as a tested prototype. See the status below.

</details>

<details>
<summary><b>Is it a Cisco or Microsoft product?</b></summary>
<br>

No. It is an independent project.

</details>

## ✅ Quality and honest status

`npm test` runs 189 automated tests: the rehearsal engine against a separate reference checker, the flows, the roles, the deploy scripts, and the full story in a real browser.

| Status | What |
| --- | --- |
| ✅ Seen on a real test tenant | An earlier version of the deploy ran to the end. A full scan of the lab ISE came through a real gateway, and the app showed the fix list (29 December 2026) |
| 🧪 Tested against stand-ins only | The current deploy scripts, with all the repairs built in |
| ⏳ Not proven in the cloud yet | Teams warnings, Approvals, the Copilot help agent, the Migrate flows |
| ⏳ Never tried | A real Cisco ISE |

The full list of what is and is not verified is in [docs/REFERENCE.md](docs/REFERENCE.md#not-verified).

## 🗂️ Find your way around

| Folder | What is inside |
| --- | --- |
| `codeapp/` | The app: React, TypeScript, and the rehearsal engine |
| `solution/` | Tables, roles, connectors, 12 flows, help agent |
| `deploy/` | The deploy and lab scripts |
| `local/` | The simulator and the look-alike ISE |
| `tests/` | The automated tests |
| `docs/` | [Reference](docs/REFERENCE.md), video and pictures |

---

<div align="center">

**Ask your team one question this week: who gets locked out on day one?**

If nobody knows, rehearse it.

Built by **Kirolos**, Power of Automation

<sub>Independent project, not a Cisco or Microsoft product. Cisco, ISE, Microsoft, Entra and Power Platform are trademarks of their owners.</sub>

</div>
