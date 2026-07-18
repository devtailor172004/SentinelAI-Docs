<div align="center">
  <br/>
  <img src="https://img.shields.io/badge/Status-Active-success?style=for-the-badge" alt="Active"/>
  <img src="https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python" alt="Python"/>
  <img src="https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js" alt="Next.js"/>
  <img src="https://img.shields.io/badge/FastAPI-0.111-green?style=for-the-badge&logo=fastapi" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/PostgreSQL-16-31648D?style=for-the-badge&logo=postgresql" alt="PostgreSQL"/>
  <br/><br/>

  # 🛡️ NEXUS SECURITY
  
  ### The AI-Powered Cybersecurity Intelligence Platform
  
  **Real-time threat detection · Attack path analysis · Automated compliance · Cloud security**
  
  <br/>
  
  [![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)](https://github.com/devtailor172004)
  [![Next.js](https://img.shields.io/badge/Made%20with-Next.js-000000?style=for-the-badge&logo=next.js)](https://nextjs.org/)
  [![Python](https://img.shields.io/badge/Powered%20by-Python-3776AB?style=for-the-badge&logo=python)](https://python.org/)
  
  <br/>
</div>

---

## ✨ Overview

**NEXUS SECURITY** is a comprehensive, AI-powered cybersecurity platform that unifies security monitoring, threat intelligence, vulnerability management, compliance automation, and incident response into a single, elegant dashboard.

Built with a modern stack — **Next.js 14** frontend with TypeScript, **FastAPI** Python backend, **PostgreSQL** database, **Redis** caching, and **Neo4j** graph database — it provides enterprise-grade security capabilities with a beautiful, intuitive interface.

> **Note:** This is the **documentation repository** for the NEXUS SECURITY project. The source code is hosted in a private repository. This README serves as a complete guide to understand the platform's architecture, features, and capabilities.

---

## 🎯 Key Features

### 🔐 Security Dashboard
Real-time security posture visualization with interactive score gauges, trend charts, asset statistics, and recent alerts. Get an instant overview of your organization's security health.

### 🌍 Threat Intelligence
Live CVE monitoring with real-world threat data, global threat mapping with interactive world map, MITRE ATT&CK framework integration, and indicator of compromise (IOC) tracking.

### 🔗 Attack Path Analysis
AI-generated attack chains showing how an attacker could compromise your organization, mapped to MITRE ATT&CK techniques with detailed remediation steps.

### 🕸️ Knowledge Graph
Interactive graph visualization showing relationships between assets, findings, secrets, and threat data using ReactFlow with zoom, pan, and node exploration.

### ☁️ Cloud Security
Multi-cloud security monitoring for AWS, Azure, and GCP with automated resource discovery, security scanning, and misconfiguration detection.

### 📦 Container Security
Container image vulnerability scanning with severity scoring, and Kubernetes manifest validation with security policy checks.

### 🔌 API Security
REST API endpoint discovery, authentication analysis, rate limiting checks, and OWASP API Top 10 vulnerability scanning.

### 📜 IaC Security
Infrastructure as Code validation for Terraform, CloudFormation, Kubernetes, and Ansible with security misconfiguration detection.

### 🔑 Secret Intelligence
Detection and management of exposed API keys, tokens, passwords, and credentials across repositories and infrastructure.

### 🤖 AI Copilot
LLM-powered security assistant that answers questions about your security posture, helps investigate incidents, and provides remediation guidance.

### 📋 Compliance Automation
Automated compliance scanning for SOC 2, ISO 27001, PCI DSS, NIST CSF, OWASP ASVS, and CIS Benchmarks with detailed gap analysis.

### 🚨 Incident Response
Timeline-based incident management with severity tracking, SLA monitoring, evidence collection, and automated response workflows.

### 📊 Reports & Analytics
Generate executive summaries, technical reports, developer-focused findings, and compliance documentation in Markdown, PDF, or DOCX format.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    🖥️ Frontend (Next.js 14)                  │
│  ┌─────────┐ ┌──────────┐ ┌────────┐ ┌──────────────────┐  │
│  │Dashboard│ │Threat Intel│ │Attack  │ │ Knowledge Graph  │  │
│  │   UI    │ │   World   │ │Path Viz│ │  (ReactFlow)     │  │
│  └─────────┘ │Map & CVEs │ └────────┘ └──────────────────┘  │
│              └──────────┘                                    │
│  ┌─────────┐ ┌──────────┐ ┌────────┐ ┌──────────────────┐  │
│  │  Cloud   │ │Container │ │  IaC   │ │   AI Copilot     │  │
│  │ Security │ │ Security │ │Security│ │  (Chat + Actions) │  │
│  └─────────┘ └──────────┘ └────────┘ └──────────────────┘  │
│                                                             │
│  🧠 State: Zustand    🎨 UI: Tailwind + Framer Motion       │
│  📊 Charts: Recharts  🎯 Graph: ReactFlow                   │
└──────────────────┬──────────────────────────────────────────┘
                   │ REST API (JSON)
                   ▼
┌─────────────────────────────────────────────────────────────┐
│                    ⚙️ Backend (FastAPI)                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐  │
│  │   Auth   │ │ Dashboard│ │  Threat  │ │   Services   │  │
│  │  JWT +   │ │  Stats   │ │  Intel   │ │  (AI, Scan,  │  │
│  │  OAuth   │ │  & Data  │ │  Feeds   │ │  Reports)    │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐  │
│  │  Models  │ │  Workers │ │  Celery  │ │  20+ API     │  │
│  │SQLAlchemy│ │ (Threat) │ │  Tasks   │ │  Endpoints   │  │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘  │
└──────────────┬──────────────────────┬──────────────────────┘
               │                      │
               ▼                      ▼
┌──────────────────┐   ┌──────────────────────────────────┐
│  🗄️ PostgreSQL   │   │  🔗 Neo4j Graph Database         │
│  • Users & Auth  │   │  • Asset Relationships           │
│  • Assets &      │   │  • Attack Path Mapping           │
│    Findings      │   │  • Threat Connections             │
│  • Incidents     │   └──────────────────────────────────┘
│  • Reports       │
│  • Compliance    │   ┌──────────────────────────────────┐
│    Scans         │   │  ⚡ Redis Cache                  │
└──────────────────┘   │  • Session Storage               │
                       │  • Rate Limiting                 │
                       │  • Task Queue (Celery)           │
                       └──────────────────────────────────┘
```

### Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Next.js 14 + TypeScript | Server-rendered React app |
| **State** | Zustand | Client-side state management |
| **UI** | Tailwind CSS + Framer Motion | Dark-themed glassmorphism UI |
| **Charts** | Recharts + Score Gauges | Security metrics visualization |
| **Graph** | ReactFlow | Knowledge graph visualization |
| **Backend** | FastAPI (Python 3.11) | REST API with auto-docs |
| **Auth** | JWT + Clerk | Auth + Google OAuth |
| **ORM** | SQLAlchemy 2.0 | Database ORM |
| **Database** | PostgreSQL 16 | Primary data store |
| **Graph DB** | Neo4j 5 | Relationship/Graph data |
| **Cache** | Redis 7 | Caching & message broker |
| **AI/LLM** | LangChain + Ollama/OpenAI | AI Copilot engine |

---

## 🚀 Quick Start

### Prerequisites

```bash
# Python 3.11+
python3 --version

# Node.js 18+
node --version

# Docker & Docker Compose (for databases)
docker --version
docker compose version
```

### 1. Clone & Setup

```bash
# Clone the repository
git clone https://github.com/devtailor172004/SentinelAI.git
cd SentinelAI

# Backend setup
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd ..

# Frontend setup
cd frontend
npm install
cd ..
```

### 2. Start Databases

```bash
docker compose up -d postgres redis neo4j
```

### 3. Configure Environment

```bash
# Backend
cp backend/.env.example backend/.env
# Edit backend/.env with your settings

# Frontend
cp frontend/.env.example frontend/.env.local
```

### 4. Seed & Run

```bash
# Seed the database with sample data
cd backend
source venv/bin/activate
python3 seed_comprehensive.py
python3 seed_extra.py

# Start the backend
python3 start_daemon.py
# API: http://localhost:8000
# Docs: http://localhost:8000/docs

# Start the frontend (in a new terminal)
cd frontend
npm run dev
# App: http://localhost:3000
```

### 5. Login

| Credential | Value |
|-----------|-------|
| **Email** | `dev@sentinelai.local` |
| **Password** | `dev123` |
| **Or** | Sign in with Google (if configured) |

---

## 🎨 Pages & Features

### 📊 Dashboard (`/dashboard`)
- Security posture score with animated gauge
- Real-time alerts and notifications
- Asset distribution charts
- Vulnerability trend graphs
- Quick action cards for common tasks

### 🛡️ Threat Intelligence (`/threat-intel`)
- **World Map** — Interactive global threat map with live threat markers, severity indicators, and animated connections. Scroll to zoom, drag to pan.
- **CVEs** — Tracked CVEs with severity badges, exploit availability, KEV catalog status
- **Advisories** — Security advisories from CISA, CrowdStrike, GHSA, NVD, AlienVault
- **MITRE ATT&CK** — Framework techniques grouped by tactic with detection counts
- **IOCs** — Indicators of compromise with confidence scoring and geolocation

### 🔗 Attack Paths (`/attack-paths`)
- AI-generated attack chain analysis
- Visual step-by-step attack flow with MITRE techniques
- Risk scoring and confidence metrics
- Detailed remediation steps for each attack path
- Active/Mitigated/Investigating status tracking

### 🕸️ Knowledge Graph (`/knowledge-graph`)
- Interactive entity relationship visualization
- Nodes for assets, findings, secrets, containers, cloud accounts
- Search and filter by node type
- Click to view node details and properties
- Minimap navigation and zoom controls

### ☁️ Cloud Security (`/cloud-security`)
- Multi-cloud account management (AWS, Azure, GCP)
- Automated resource discovery and inventory
- Security misconfiguration scanning
- Per-account security findings with remediation

### 🐳 Container Security (`/container-security`)
- **Image Scanning** — Vulnerability scanning for Docker images with severity breakdown
- **Kubernetes Validation** — YAML/JSON manifest security analysis with policy checks
- Score-based pass/fail assessment

### 📡 API Security (`/api-security`)
- REST API endpoint discovery and analysis
- Authentication requirement detection
- Rate limiting verification
- OWASP API Top 10 vulnerability scanning
- OpenAPI/Swagger spec upload analysis

### 🏗️ IaC Security (`/iac`)
- Code validation for Terraform, CloudFormation, K8s, Ansible
- Security misconfiguration detection
- Line-level finding reporting with remediation
- File upload support for batch analysis

### 🔑 Secret Intelligence (`/secrets`)
- Detection of exposed API keys, tokens, passwords, credentials
- Severity-based classification (Critical/High/Medium/Low)
- Status management (Open/Resolved/False Positive/Accepted Risk)
- Risk analysis with business impact assessment
- Evidence viewing and remediation guidance

### 🤖 AI Copilot (`/copilot`)
- LLM-powered security assistant
- Ask questions about your security posture
- Investigate incidents with AI guidance
- Get remediation recommendations
- Supports Ollama, OpenAI, and Gemini backends

### 📋 Compliance (`/compliance`)
- Automated compliance scanning
- **Frameworks**: SOC 2, ISO 27001, PCI DSS, NIST CSF, OWASP ASVS, CIS
- Score-based pass/fail assessment per framework
- Detail panels showing passed/failed controls
- Gap analysis and compliance reporting

### 🚨 Incidents (`/incidents`)
- Timeline-based incident management
- Severity and status tracking (Open/Investigating/Contained/Resolved)
- Evidence collection and IOC identification
- SLA monitoring with breach alerts
- Manual incident creation and updates

### 📊 Reports (`/reports`)
- Generate executive, technical, developer, and compliance reports
- Multiple output formats (Markdown, PDF, DOCX)
- Report history and download management
- Automated report generation

---

## 🔐 Authentication

The platform supports **two authentication methods**:

### 1. JWT (Primary)
- Email/password login with bcrypt password hashing
- Access tokens (30 min expiry)
- Refresh tokens (7 day expiry) for seamless sessions
- Role-based access control (admin, security_engineer, viewer, auditor)

### 2. Google OAuth via Clerk (Optional)
- One-click Google Sign-In
- Automatic user provisioning
- Seamless session management
- Configure with Clerk API keys in `.env.local`

---

## 🧠 AI Capabilities

The AI Copilot supports multiple LLM backends:

| Provider | Setup | Model |
|----------|-------|-------|
| **Ollama** (local) | Set `OLLAMA_BASE_URL` | llama3.2, mistral, codellama |
| **OpenAI** | Set `OPENAI_API_KEY` | gpt-4o-mini, gpt-4o |
| **Gemini** | Set `GEMINI_API_KEY` | gemini-pro |

Configure via `LLM_PROVIDER` in backend `.env`.

### What the AI Can Do:
- 🔍 Analyze security findings and suggest remediation
- 🗺️ Map vulnerabilities to MITRE ATT&CK techniques
- 📝 Generate incident reports and summaries
- 💡 Answer questions about security best practices
- 🔄 Automate common security workflows

---

## 📁 API Overview

The backend exposes **20+ REST API modules**:

| Endpoint | Module | Description |
|----------|--------|-------------|
| `/api/v1/auth/*` | Authentication | Login, register, refresh, MFA |
| `/api/v1/dashboard/*` | Dashboard | Security posture, stats, trends |
| `/api/v1/threat-intel/*` | Threat Intel | CVEs, advisories, IOCs, feeds |
| `/api/v1/attack-paths/*` | Attack Paths | Chain analysis, MITRE mapping |
| `/api/v1/graph/*` | Knowledge Graph | Nodes, relationships, search |
| `/api/v1/cloud/*` | Cloud Security | Accounts, resources, findings |
| `/api/v1/containers/*` | Container Security | Images, scans, K8s validation |
| `/api/v1/api-security/*` | API Security | Scans, specs, OWASP analysis |
| `/api/v1/iac/*` | IaC Security | Validate, upload, results |
| `/api/v1/secrets/*` | Secrets | Findings, summary, status |
| `/api/v1/compliance/*` | Compliance | Frameworks, scans, reports |
| `/api/v1/incidents/*` | Incidents | CRUD, timeline, status |
| `/api/v1/reports/*` | Reports | Generate, list, download |
| `/api/v1/copilot/*` | AI Copilot | Chat, analyze, suggest |
| `/api/v1/assets/*` | Assets | Inventory, scanning, details |
| `/api/v1/repositories/*` | Repos | Connect, scan, findings |
| `/api/v1/osint/*` | OSINT | Recon, breach data, DNS |
| `/api/v1/website/*` | Website Security | SSL, headers, vulns |
| `/api/v1/artifacts/*` | Artifacts | Upload, analyze, results |
| `/api/v1/notifications/*` | Notifications | List, read, preferences |

API documentation is auto-generated at `http://localhost:8000/docs` (Swagger UI).

---

## 🎯 Use Cases

### For Security Teams
- Monitor security posture across cloud, containers, and code
- Prioritize vulnerabilities with attack path analysis
- Automate compliance scanning and reporting
- Investigate and respond to incidents with timeline tracking

### For DevOps/Platform Teams
- Scan IaC for misconfigurations before deployment
- Validate Kubernetes manifests against security policies
- Detect secrets and credentials in repositories
- Monitor container images for vulnerabilities

### For Executives
- Executive dashboard with high-level security metrics
- Compliance status across multiple frameworks
- Risk scoring with trend analysis
- Automated compliance reports

---

## 🛠️ Development Commands

```bash
# Backend (with auto-reload)
cd backend && source venv/bin/activate
uvicorn app.main:app --reload --port 8000

# Frontend (with hot reload)
cd frontend && npm run dev

# Type check the frontend
cd frontend && npx tsc --noEmit

# Run database migrations
cd backend && source venv/bin/activate
alembic upgrade head

# Seed fresh data
cd backend && source venv/bin/activate
python3 seed_comprehensive.py
python3 seed_extra.py
```

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. 🐛 **Report bugs** — Open an issue describing the problem
2. 💡 **Suggest features** — Share your ideas for improvements
3. 🔧 **Submit PRs** — Fork the repo and submit pull requests

### Development Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

```
MIT License

Copyright (c) 2026 shreexdev

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

<div align="center">
  <br/>
  <h3>Built with ❤️ by shreexdev</h3>
  <br/>
  <p>
    <a href="https://github.com/devtailor172004">
      <img src="https://img.shields.io/badge/GitHub-@devtailor172004-181717?style=for-the-badge&logo=github" alt="GitHub"/>
    </a>
    <a href="https://x.com/SoulBrook23825">
      <img src="https://img.shields.io/badge/X-@SoulBrook23825-000000?style=for-the-badge&logo=x" alt="X"/>
    </a>
    <a href="https://t.me/devtailor17">
      <img src="https://img.shields.io/badge/Telegram-@devtailor17-26A5E4?style=for-the-badge&logo=telegram" alt="Telegram"/>
    </a>
  </p>
  <br/>
  <p>
    <img src="https://img.shields.io/badge/Next.js-14-000000?logo=next.js" alt="Next.js"/>
    <img src="https://img.shields.io/badge/FastAPI-0.111-009688?logo=fastapi" alt="FastAPI"/>
    <img src="https://img.shields.io/badge/TypeScript-5.4-3178C6?logo=typescript" alt="TypeScript"/>
    <img src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python" alt="Python"/>
    <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql" alt="PostgreSQL"/>
    <img src="https://img.shields.io/badge/Redis-7-DC382D?logo=redis" alt="Redis"/>
    <img src="https://img.shields.io/badge/Neo4j-5-4581C3?logo=neo4j" alt="Neo4j"/>
  </p>
  <br/>
  <p>
    <strong>NEXUS SECURITY</strong> — <em>See everything. Secure everything.</em>
  </p>
  <br/>
</div>
