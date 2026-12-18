<div align="center">

<img src="docs/assets/hero-banner.svg" alt="AssignDocAI Web Portal — Production Deployment Instance" width="100%" />

<br />

# 🌐 AssignDocAI Web Portal

### Live Production Hosting &amp; Cloud Deployment Instance for AssignDocAI

[![Production Status](https://img.shields.io/badge/Production-assigndocai.qzz.io-22D3EE?style=for-the-badge&logo=vercel&logoColor=white)](https://assigndocai.qzz.io)
[![Vercel App](https://img.shields.io/badge/Vercel-assigndocaiqzzio.vercel.app-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://assigndocaiqzzio.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL_RLS-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)

<p>
  <a href="https://assigndocai.qzz.io"><strong>Visit Live Platform</strong></a> •
  <a href="https://github.com/fazil-dev-tech/assigndocai"><strong>Primary Flagship Repo</strong></a> •
  <a href="#-deployment-architecture"><strong>Architecture</strong></a> •
  <a href="#-getting-started"><strong>Getting Started</strong></a>
</p>

</div>

---

Production cloud deployment repository for **AssignDocAI**, delivering live access to the AI report wizard, interactive document editor, system architecture explorer (`/architecture`), and multi-format DOCX/PDF/HTML export services.

> For core platform history and upstream development, see the primary repository: [**fazil-dev-tech/assigndocai**](https://github.com/fazil-dev-tech/assigndocai).

---

## 🧭 Deployment Architecture

```mermaid
flowchart LR
  Domain["assigndocai.qzz.io"] --> Edge["Vercel Edge Network"]
  Edge --> App["Next.js 15 App Router + Crystal Glass UI"]
  App --> API["Serverless Export & AI API Routes"]
  API --> Supabase["Supabase PostgreSQL + RLS"]
```

---

## 🚀 Getting Started

```bash
# Clone the portal repository
git clone https://github.com/fazil-dev-tech/assigndocai.qzz.io.git
cd assigndocai.qzz.io

# Install dependencies & start local development
npm install
npm run dev
```

---

<div align="center">
  <sub>Built by <a href="https://github.com/fazil-dev-tech">Mohamed Fazil (@fazil-dev-tech)</a> · Distributed under the <a href="LICENSE">MIT License</a>.</sub>
</div>
