<div align="center">
  <img
    src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=32&pause=1200&color=6A5ACD&center=true&vCenter=true&width=800&height=90&lines=Hi%2C+I'm+Poojan+Ghetiya;Full+Stack+Developer;Backend+%26+Infrastructure+Engineer;I+build+backends+that+hold+up+in+production"
    alt="Poojan Ghetiya, Full Stack Developer and Backend Engineer"
  />

  <p>
    <a href="https://poojan.technokari.com"><b>poojan.technokari.com</b></a> ·
    <a href="https://poojan.technokari.com/blog">Writing</a> ·
    <a href="https://www.linkedin.com/in/ghetiyapoojan">LinkedIn</a> ·
    <a href="https://poojan.technokari.com/resume">Resume</a>
  </p>
  <p><i>Ahmedabad, Gujarat, India</i></p>
</div>

---

### Full Stack Developer & Backend Engineer

**I build backends that hold up in production.**

I own the backend, PostgreSQL database and Google Cloud (GCP) infrastructure of an institutional
food-services SaaS running across campuses, workplaces and hospitals in India. I'm the sole owner
of that layer: schema, APIs, servers, deploys and the pager.

- Scaled the platform from **1,000 → 20,000+ registered users** with **zero planned outages**
- Now serving **75,000+ meal checkouts a month** and **120,000+ API requests a day**
- Cut the **AWS bill by ~60%** by fixing logging and static-asset serving, not downgrading instances,
  then moved the platform to Google Cloud (GCP)
- Moved it to zero-downtime deploys on PM2 cluster mode behind NGINX

🏆 **Winner, Smart India Hackathon 2024** (national level) · Future Leaders Program scholar,
IÉSEG Paris & University of Kent

---

## What I Work On

- Backend APIs that stay correct under concurrency: idempotency, row-level locking, explicit state machines
- PostgreSQL schema design, indexing and query tuning at production load
- Distributed correctness: transactional outbox, at-least-once delivery, reconciliation sweeps
- Cloud infrastructure and runtime ownership on Google Cloud (GCP), earlier on AWS: NGINX, SSL, PM2, CI/CD
- Multi-tenant SaaS architecture, tenant isolation and fine-grained access control
- Real-time systems over WebSockets, and payment-gateway integration

---

## Writing

I publish long-form engineering posts drawn from running a production SaaS: the honest version,
including what broke.

- [You Probably Don't Need Kafka: A Durable Outbox and Job Queue in Plain Postgres](https://poojan.technokari.com/blog/postgres-outbox-instead-of-kafka)
- [Never Trust the Client to Create the Order: Making Payment the Source of Truth](https://poojan.technokari.com/blog/payment-webhook-source-of-truth)
- [15 Production Mistakes I Made Scaling a Node.js SaaS to 20,000 Users](https://poojan.technokari.com/blog/production-mistakes-scaling-nodejs-saas)
- [Everything I Got Wrong Building Real-Time Order Tracking with Socket.IO](https://poojan.technokari.com/blog/realtime-order-tracking-socketio-mistakes)
- [Fine-Grained RBAC for a Multi-Tenant SaaS, Without a Policy Engine](https://poojan.technokari.com/blog/fine-grained-rbac-without-policy-engine)
- [How I Cut AWS Costs by 60% by Fixing Infrastructure Inefficiencies](https://poojan.technokari.com/blog/aws-cost-reduction)

**→ [All articles at poojan.technokari.com/blog](https://poojan.technokari.com/blog)**

---

## Stack

**Backend & real-time:** Node.js, TypeScript, Express, REST API design, WebSockets, PM2

![Node.js](https://img.shields.io/badge/Node.js-111111?style=flat&logo=node.js)
![TypeScript](https://img.shields.io/badge/TypeScript-111111?style=flat&logo=typescript)
![Express](https://img.shields.io/badge/Express-111111?style=flat&logo=express)
![Socket.IO](https://img.shields.io/badge/Socket.IO-111111?style=flat&logo=socketdotio)
![PM2](https://img.shields.io/badge/PM2-111111?style=flat)

**Data:** PostgreSQL (indexing, query tuning, row-level locking), Supabase, MongoDB, Redis

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-111111?style=flat&logo=postgresql)
![Supabase](https://img.shields.io/badge/Supabase-111111?style=flat&logo=supabase)
![MongoDB](https://img.shields.io/badge/MongoDB-111111?style=flat&logo=mongodb)
![Redis](https://img.shields.io/badge/Redis-111111?style=flat&logo=redis)
![MySQL](https://img.shields.io/badge/MySQL-111111?style=flat&logo=mysql)

**Cloud & DevOps:** Google Cloud (GCP), AWS EC2/S3, NGINX, Linux, SSL, GitHub Actions, zero-downtime CI/CD

![Google Cloud](https://img.shields.io/badge/Google%20Cloud-111111?style=flat&logo=googlecloud)
![AWS](https://img.shields.io/badge/AWS-111111?style=flat&logo=amazonaws)
![NGINX](https://img.shields.io/badge/NGINX-111111?style=flat&logo=nginx)
![Linux](https://img.shields.io/badge/Linux-111111?style=flat&logo=linux)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-111111?style=flat&logo=githubactions)
![Docker](https://img.shields.io/badge/Docker-111111?style=flat&logo=docker)
![Vercel](https://img.shields.io/badge/Vercel-111111?style=flat&logo=vercel)

**Frontend:** React.js, Next.js, Tailwind CSS

![React](https://img.shields.io/badge/React-111111?style=flat&logo=react)
![Next.js](https://img.shields.io/badge/Next.js-111111?style=flat&logo=next.js)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-111111?style=flat&logo=tailwindcss)

**Applied LLMs:** integrating models where they earn their place, not everywhere

![OpenAI](https://img.shields.io/badge/OpenAI-111111?style=flat&logo=openai)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-111111?style=flat&logo=google)
![Anthropic Claude](https://img.shields.io/badge/Claude-111111?style=flat&logo=anthropic)

---

## How I Approach Engineering

- **The server decides, never the client.** Prices, permissions and state are computed server-side.
- **Assume every message arrives twice, or not at all.** Design for at-least-once, make effects idempotent.
- **Use the database you already run.** Postgres does queues, locking and consistency well enough that
  most teams reaching for a broker didn't need one yet.
- **Optimise what production tells you, not what you suspect.** Every real win came from a slow-query
  log or a billing dashboard.
- Own the problem, not just the code. Design data before business logic.
- Use AI as leverage, not as a crutch.

---

## Connect

- 🌐 Portfolio & blog: **https://poojan.technokari.com**
- 💼 LinkedIn: https://www.linkedin.com/in/ghetiyapoojan
- ✉️ Email: swe.poojan@gmail.com

Open to freelance, consulting and full-time backend work.
