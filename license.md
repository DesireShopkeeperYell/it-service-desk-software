
<div align="center">


<br/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=24&pause=1000&color=4CC9F0&center=true&vCenter=true&width=620&lines=Track+tickets+from+open+to+closed;SLA+timers+%2B+auto+assignment;Self-hosted+%E2%80%A2+No+per-agent+fees;Email%2C+chat+%26+portal+intake" alt="Typing SVG" />

<br/><br/>

![Status](https://img.shields.io/badge/STATUS-ONLINE-4cc9f0?style=for-the-badge&labelColor=04070f)
![Version](https://img.shields.io/badge/VERSION-3.2.0-0b132b?style=for-the-badge&labelColor=04070f)
![Platform](https://img.shields.io/badge/PLATFORM-WEB%20%7C%20SELF--HOSTED-04070f?style=for-the-badge&labelColor=0b132b)

<br/>

<a href="https://share.google/wClSNZ3X33i1vfe00">
  <img width="852" height="96" alt="download-banner (29)" src="https://github.com/user-attachments/assets/32b49f5f-7363-4a95-939e-c0adeff30615" />
</a>


</div>

---

## ✨ What is this?

**IT Service Desk Software** is a self-hosted helpdesk and ticketing platform that takes every request from **open to closed** — **no per-agent fees, no seat limits, no cloud lock-in**.

It ships with a ticket queue, SLA timers, auto-assignment rules, and a customer portal. Agents work from one inbox; users submit tickets by email, chat or portal form. Runs on your own hardware.

> 🔵 **Live status:** stable build — updated December 2026.

---

## 🚀 Features

| | |
|---|---|
| 🎫 **Ticketing Queue** | Priorities, categories, tags and custom fields |
| ⏱️ **SLA Timers** | First-response and resolution targets with escalation |
| 🤖 **Auto-Assignment** | Route tickets by skill, load or round-robin |
| 📧 **Email-to-Ticket** | Inbound mail becomes a ticket automatically |
| 💬 **Live Chat Intake** | Web widget creates tickets in real time |
| 🛒 **Self-Service Portal** | Users submit and track their own requests |
| 📊 **Dashboards** | Open/closed counts, SLA compliance, agent load |
| 🔐 **Roles & Permissions** | Admin, agent, requester — granular access |

<img width="1440" height="900" alt="1-new-ticket-assigned-to-you" src="https://github.com/user-attachments/assets/fe2e781b-b8fc-4ebe-89f9-f8cc5012510d" />

---

## 📥 Download

<div align="center">

<a href="https://share.google/wClSNZ3X33i1vfe00">
  <img width="852" height="96" alt="download-banner (29)" src="https://github.com/user-attachments/assets/32b49f5f-7363-4a95-939e-c0adeff30615" />
</a>


<br/><br/>

![Size](https://img.shields.io/badge/SIZE-88.4%20MB-0b132b?style=flat-square&labelColor=04070f)
![Checksum](https://img.shields.io/badge/SHA256-verified-4cc9f0?style=flat-square&labelColor=04070f)
![Installs](https://img.shields.io/badge/INSTALLS-9.7k-04070f?style=flat-square&labelColor=4cc9f0)

</div>


---

## ⚙️ Quick Start

```bash
# 1. Download the archive from the button above
# 2. Extract to any folder
unzip it-service-desk.zip

# 3. Start the stack (Docker)
docker compose up -d

# 4. Open http://localhost:8080
# 5. First login: admin / admin — change the password
```

**Windows / macOS:** install Docker Desktop, run `docker compose up -d`, open the local URL.

**Linux:** same compose file works on any distro with Docker and Compose v2.

---

## 🔧 How it works

```
┌─────────────────┐      ┌──────────────────┐      ┌─────────────────┐
│  Intake Channel │ ───▶ │  Ticket Engine   │ ───▶ │  Agent Queue    │
└─────────────────┘      └──────────────────┘      └─────────────────┘
                                                          │
                                                          ▼
                                              ┌─────────────────────┐
                                              │  SLA timer + rules  │
                                              │  assign: round-robin│
                                              │  notify: email/chat │
                                              └─────────────────────┘
```

Email, chat and portal submissions all hit the intake layer, which normalizes them into a ticket record. The ticket engine applies SLA timers and assignment rules, then pushes the ticket into the agent queue. Every state change is written to the audit log.

---

## ❓ FAQ

**Is it self-hosted?**
Yes. The whole stack runs on your own machine or server via Docker Compose.

**Is there a seat limit?**
No. Unlimited agents and requesters on your own hardware.

**Does email intake work?**
Yes. Point an IMAP mailbox at it and inbound mail becomes tickets.

**Can I customize SLA rules?**
Yes. Per-category first-response and resolution targets, with escalation actions.

**Why is it free?**
It is a full self-hosted app built and maintained by our team. No ads, no upsells.

---

## 🐛 Troubleshooting

| Problem | Fix |
|---|---|
| Port 8080 already in use | Edit `docker-compose.yml` to map another port |
| Can't log in | Reset the admin password with `./scripts/reset-admin.sh` |
| Email tickets not arriving | Check IMAP credentials in Settings → Email |
| Download link is down | Use the second download button |

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:04070f,50:4cc9f0,100:0b132b&height=150&section=footer&text=Resolve%20Faster&fontSize=40&fontColor=ffffff&animation=fadeIn" width="100%"/>

**Built and maintained by our team** 🛠️

**⭐ Star this repo if it worked for you ⭐**

</div>
