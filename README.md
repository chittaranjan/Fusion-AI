# Fusion AI - Enterprise Agentic Workflow Platform

> Oracle Fusion AI Software Engineer Interview Preparation & Enterprise AI Learning Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

## 🎯 Purpose

This repository serves as a comprehensive preparation hub for **Oracle Fusion AI Software Engineer** interviews and enterprise AI engineering excellence. It combines structured learning materials, hands-on projects, and production-grade engineering practices to build expertise in:

- **Enterprise Agentic Workflow Systems**
- **Production RAG Architectures**
- **Distributed AI Systems at Scale**
- **Multi-Agent Orchestration**
- **Enterprise Security & Governance**

## 🏗️ What is Oracle Fusion AI?

Oracle Fusion AI is an **enterprise workflow orchestration platform** that powers intelligent automation across Oracle Fusion Applications. It's not a pure LLM research platform—it's an **enterprise-grade system** for:

- 🔄 Automating business workflows with AI agents
- 👤 Human-in-the-loop approvals and governance
- 🔐 RBAC-aware AI execution
- 🛠️ Secure tool orchestration
- 📊 Distributed observability and audit logging

**Architecture Model:**
```
Fusion Applications
       ↓
  Fusion AI Layer
       ↓
  AI Agent Studio
       ↓
 Agentic Workflows
       ↓
 Enterprise Actions
```

## 📚 Repository Structure

```
FusionAI/
├── README.md                          # This file
├── CLAUDE.md                          # Claude Code project instructions
├── .gitignore                         # Git ignore rules
│
├── rules/                             # Engineering guidelines
│   ├── oracle-fusion-ai-context.md    # Platform understanding
│   ├── learning-style-rules.md        # Pedagogical approach
│   ├── interview-mode-rules.md        # Interview preparation
│   ├── project-architecture-rules.md  # Tech stack & patterns
│   ├── coding-standards.md            # Code quality guidelines
│   ├── system-design-rules.md         # Distributed systems patterns
│   └── enterprise-ai-rules.md         # Production AI principles
│
├── study-materials/                   # 12-week learning roadmap
│   ├── README.md                      # Study materials overview
│   ├── weeks-1-3-backend-fundamentals.md
│   ├── weeks-4-6-rag-mastery.md
│   ├── weeks-7-9-agents-orchestration.md
│   └── weeks-10-12-enterprise-interview.md
│
├── docs/                              # Documentation
│   └── oracle-fusion-ai-vs-salesforce-agentforce-comparison.md
│
├── commands/                          # Command implementations
│   └── generate-study-plan.md
│
└── .claude/                           # Claude Code configuration
    └── commands/
        └── generate-study-plan.md     # Custom slash command
```

## 🚀 Getting Started

### Prerequisites

- **Claude Code** (CLI, Desktop, or Web)
- **Git** for version control
- **Docker** (for containerized projects)
- **Programming Languages:**
  - Python 3.10+ (FastAPI, LangChain)
  - Java 17+ (Spring Boot)
  - Node.js 18+ (React)

### Quick Start

1. **Clone the repository:**
   ```bash
   git clone git@github.com:chittaranjan/Fusion-AI.git
   cd Fusion-AI
   ```

2. **Open with Claude Code:**
   ```bash
   claude code .
   ```

3. **Generate your personalized study plan:**
   ```
   /generate-study-plan
   ```

4. **Start with Week 1:**
   ```bash
   open study-materials/weeks-1-3-backend-fundamentals.md
   ```

## 📖 Learning Path

### **Phase 1: Backend Foundations (Weeks 1-3)**
- REST API design with Spring Boot & FastAPI
- PostgreSQL + Redis architecture
- Async processing & message queues
- Distributed systems fundamentals

### **Phase 2: RAG Mastery (Weeks 4-6)**
- Vector databases (ChromaDB, Pinecone)
- Embedding strategies & chunking
- Retrieval optimization & reranking
- Hybrid search & query construction
- Evaluation frameworks

### **Phase 3: AI Agents & Orchestration (Weeks 7-9)**
- Tool calling & function execution
- Agent state management
- Multi-agent coordination
- Workflow state machines
- Human-in-the-loop patterns

### **Phase 4: Enterprise Production (Weeks 10-12)**
- RBAC & multi-tenancy
- Security (prompt injection, data isolation)
- Observability (tracing, monitoring)
- Scalability patterns
- Interview preparation & system design

## 🛠️ Technologies Covered

### Backend
- **Spring Boot** (Java) - Enterprise APIs
- **FastAPI** (Python) - AI microservices
- **PostgreSQL** - Relational data
- **Redis** - Caching & sessions

### AI/ML Stack
- **LangChain** / **LlamaIndex** - RAG frameworks
- **ChromaDB** / **Pinecone** - Vector databases
- **OpenAI** / **Claude** - LLM APIs
- **Sentence Transformers** - Embeddings

### Infrastructure
- **Docker** & **Kubernetes** - Containerization
- **Kafka** - Event streaming
- **Prometheus** & **Grafana** - Monitoring
- **OpenTelemetry** - Distributed tracing

### Frontend
- **React** - UI development
- **TypeScript** - Type safety

## 🎓 Custom Claude Commands

This repository includes custom slash commands for Claude Code:

### `/generate-study-plan`
Generates a personalized 12-week learning roadmap optimized for Oracle Fusion AI interviews.

**Features:**
- Adaptive difficulty progression
- Hands-on projects aligned with interview topics
- Weekly milestones and deliverables
- Interview-style system design exercises
- Production engineering focus

## 🎯 Learning Philosophy

This platform follows these principles:

1. **Production-First**: Every concept is taught in the context of real-world systems
2. **Tradeoff-Driven**: Understand *why* choices matter, not just *what* they are
3. **Scale-Aware**: Learn what breaks at 10x, 100x, 1000x scale
4. **Interview-Ready**: Practice system design and architecture discussions
5. **Enterprise-Focused**: Security, governance, and observability from day one

## 🔥 Key Differentiators

### vs. Generic AI Tutorials
- ✅ **Production engineering** over toy examples
- ✅ **Enterprise constraints** (security, compliance, governance)
- ✅ **Distributed systems** patterns at scale
- ✅ **Workflow orchestration** over simple chatbots

### vs. LLM Research Courses
- ✅ **Software engineering** focus over ML theory
- ✅ **Systems architecture** over model internals
- ✅ **Backend development** over model training

## 📊 Project Progression

The learning path includes building increasingly complex systems:

1. **Basic RAG Platform** → Simple vector search Q&A
2. **Enterprise RAG** → Multi-tenancy, RBAC, audit logs
3. **AI Agent System** → Tool calling, state management
4. **Workflow Orchestration** → Multi-agent, approvals, state machines
5. **Distributed Platform** → Queues, caching, observability
6. **Production Deployment** → Docker, K8s, monitoring

## 🤝 Contributing

Contributions are welcome! Areas for improvement:

- Additional study materials and exercises
- Real-world interview questions and solutions
- Sample projects and code examples
- System design case studies
- Performance optimization guides

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- **Oracle Fusion AI Team** - For building an inspiring enterprise platform
- **Claude Code** - For AI-powered development assistance
- **Open Source Community** - For the amazing tools and frameworks

## 📧 Contact

For questions or feedback:
- GitHub Issues: [github.com/chittaranjan/Fusion-AI/issues](https://github.com/chittaranjan/Fusion-AI/issues)

---

**Start Date:** 2026-05-24  
**Target:** Oracle Fusion AI Software Engineer Interview Readiness  
**Duration:** 12 weeks of focused, production-grade learning

*Built with 🚀 for enterprise AI engineering excellence*
