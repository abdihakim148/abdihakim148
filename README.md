<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=28&pause=1000&color=58A6FF&center=true&vCenter=true&width=600&lines=Hey%2C+I'm+Abdihakim+Osman;Founder+%26+Engineer;Building+in+Rust%2C+Go+%26+Python" alt="Typing SVG" />

<br/>

[![Website](https://img.shields.io/badge/EduXal-eduxal.com-0A66C2?style=for-the-badge&logo=safari&logoColor=white)](https://eduxal.com)
[![GitHub](https://img.shields.io/badge/GitHub-abdihakim148-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/abdihakim148)

</div>

---

## Who I Am

I'm a software engineer and founder based in Nairobi. I build systems end-to-end — from low-level Rust libraries to product interfaces that real users depend on daily. I care about correctness, performance, and writing software that actually solves something worth solving.

Right now my full focus is on [EduXal](https://eduxal.com) — a platform I'm building to fix how private schools in Kenya manage their operations and track student learning. Before that I was deep in authentication systems, distributed architecture, and database internals. The common thread is building things that hold up under pressure.

---

## What I'm Building

**[EduXal](https://eduxal.com)** is an AI-powered school management platform for private schools in Kenya. The core problem it solves: teachers spend 30–40% of their working hours marking papers, and after all that work, they still don't know precisely which student is struggling with which topic.

EduXal fixes that. Teachers distribute printed assessments, photograph the completed answer sheets, and the AI marks them instantly — over 98% accuracy on real Kenyan handwritten exam papers. The system then builds a per-student, per-topic weakness profile across every subject and every term. Teachers see exactly what to revise and for whom. Students get targeted follow-up, not generic revision for the whole class.

Beyond AI marking, it handles everything else a school needs — timetable generation, M-Pesa fee collection, attendance tracking, guardian dashboards, role-based access, and multi-school support. No student devices required. Fully aligned with Kenya's CBC and 8-4-4 curricula.

Currently onboarding pilot schools in Nairobi.

---

## Projects

### 🛡️ [HiveGuard](https://github.com/abdihakim148/hiveguard)

A hexagonal authentication system in Rust. The architecture follows Ports & Adapters strictly — the core auth domain has zero knowledge of what database, API protocol, or email provider sits behind it. You swap adapters without touching business logic.

**What's done:**
- ✅ User registration, login, session management
- ✅ Argon2 password hashing
- ✅ DynamoDB adapter
- ✅ Email verification via `lettre`
- ✅ JSON-based configuration

**In progress:**
- 🚧 JWT / PASETO tokenization (switchable via feature flag)
- 🚧 3rd-party OAuth2.0 / OIDC client integration

**Planned:**
- 💡 Self-hosted OAuth2.0 / OIDC server
- 💡 YAML configuration
- 💡 Phone / SMS verification

The goal is an auth system you can drop into any project and configure for your stack — not one that forces your stack to fit it.

---

### 🎓 [EduXal](https://github.com/eduxal) *(org)*

The full EduXal platform — school management, AI assessment engine, M-Pesa integration, timetabling, and guardian-facing dashboards. Built as a multi-platform app targeting desktop, Android, and eventually iOS.

---

## Stack

### Languages

<div align="center">

[![Rust](https://skillicons.dev/icons?i=rust)](https://www.rust-lang.org)
[![Go](https://skillicons.dev/icons?i=go)](https://go.dev)
[![Python](https://skillicons.dev/icons?i=python)](https://python.org)
[![JavaScript](https://skillicons.dev/icons?i=js)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML](https://skillicons.dev/icons?i=html)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS](https://skillicons.dev/icons?i=css)](https://developer.mozilla.org/en-US/docs/Web/CSS)

</div>

### Databases

<div align="center">

[![PostgreSQL](https://skillicons.dev/icons?i=postgres)](https://www.postgresql.org)
[![MongoDB](https://skillicons.dev/icons?i=mongodb)](https://www.mongodb.com)
[![DynamoDB](https://skillicons.dev/icons?i=dynamodb)](https://aws.amazon.com/dynamodb)
[![SurrealDB](https://img.shields.io/badge/SurrealDB-FF00A0?style=for-the-badge&logo=surrealdb&logoColor=white)](https://surrealdb.com)

</div>

---

## How I Work

I don't separate "backend engineer" from "systems engineer" from "product engineer" — whatever the problem needs, I build it. That means I've gone from designing a custom RPC protocol over QUIC to debugging M-Pesa webhook reconciliation in the same week.

I prefer working close to the metal when it matters — Rust for anything that needs to be fast and correct, Go when I need concurrency without ceremony, Python when I need to move fast or work with ML tooling. I pick databases based on access patterns, not habit.

I'm also a founder, which means I think about what I build in terms of the problem it solves for a real person — not just whether the code compiles.

---

## Get in Touch

If you're a school director in Kenya interested in EduXal, or a developer who wants to talk systems, auth, or databases — reach out.

🌐 [eduxal.com](https://eduxal.com) &nbsp;|&nbsp; 💬 [WhatsApp](https://wa.me/254759762268)

---

<div align="center">
<sub>Building things that matter, one commit at a time.</sub>
</div>
