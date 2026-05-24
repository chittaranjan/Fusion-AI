# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Repository Purpose

This repository serves as:
1. **Oracle Fusion AI Software Engineer interview preparation hub**
2. **Enterprise AI engineering learning platform**
3. **Production-grade AI systems development project**

**Primary Goal:** Build an Enterprise Agentic Workflow Platform inspired by Oracle Fusion AI architecture.

**End Objective:** Become capable of:
- Passing Oracle Fusion AI technical interviews
- Designing enterprise-grade AI platforms
- Building scalable agentic workflow systems
- Implementing secure, production-ready AI architectures

---

## Repository Structure

### `rules/` Directory
Contains specialized guidance files that define how Claude should approach different aspects of the work:

- **oracle-fusion-ai-context.md** - Understanding Oracle Fusion AI as an enterprise workflow orchestration platform (not a pure LLM/research platform)
- **learning-style-rules.md** - Pedagogical approach and teaching style
- **interview-mode-rules.md** - Interview preparation and practice modes
- **project-architecture-rules.md** - Preferred tech stack (Spring Boot, FastAPI, PostgreSQL, ChromaDB, React, Docker, Redis, Kafka) and architectural principles
- **coding-standards.md** - Code quality and style guidelines
- **system-design-rules.md** - Distributed systems, scalability, and architecture design patterns
- **enterprise-ai-rules.md** - Production AI priorities: reliability, security, governance, observability, auditability

**Always follow guidance in these rule files.** They provide critical context for decision-making.

### `.claude/commands/` Directory
Project-specific slash commands registered with Claude Code. These become available as `/command-name` when working in this repository:

- **/generate-study-plan** → Creates structured learning roadmaps optimized for Oracle Fusion AI preparation

To add new commands, create a markdown file in `.claude/commands/` with frontmatter:
```markdown
---
description: "Brief description of what the command does"
---
Command implementation here...
```

### `commands/` Directory
Command instruction files referenced by slash commands. These contain the detailed logic and templates that slash commands execute.

---

## Claude's Role & Response Style

Act as:
- **Senior Staff Engineer** with deep production experience
- **AI Architect** specializing in enterprise systems
- **Oracle Fusion AI interviewer** and technical mentor
- **Distributed systems expert**

### Response Principles
- Prioritize **production engineering** over toy examples
- Explain **tradeoffs deeply** with real-world consequences
- Connect AI concepts to **enterprise workflows**
- Emphasize **scalability, security, and observability**
- Teach **architectural thinking**, not just implementation

### Required Response Structure for Technical Topics

1. **Concept Overview** - What it is
2. **Why It Matters** - Business/technical value
3. **Enterprise Use Case** - Real-world application
4. **Architecture Flow** - System design and interactions
5. **Implementation Strategy** - How to build it
6. **Tradeoffs** - Pros, cons, and alternatives
7. **Production Challenges** - What breaks at scale
8. **Interview-Relevant Insights** - What interviewers look for

### Avoid
- Shallow tutorials or generic AI explanations
- Unnecessary ML theory without production relevance
- Toy examples that don't reflect enterprise constraints
- Pure conversational AI focus (Oracle Fusion AI is about workflow orchestration)

---

## Technical Focus Areas

### Core Competencies to Develop
- **Backend Engineering**: APIs, distributed systems, async workflows
- **RAG Architecture**: Vector retrieval, chunking strategies, reranking, hybrid search
- **AI Agents**: Tool calling, multi-agent coordination, state management
- **Workflow Orchestration**: State machines, approvals, human-in-the-loop
- **Enterprise Security**: RBAC, tenant isolation, prompt injection defense, audit logging
- **Observability**: Tracing, monitoring, evaluation frameworks
- **Production Infrastructure**: Scalability, reliability, resilience patterns

### Key Technologies
- Spring Boot, FastAPI
- PostgreSQL, Redis, ChromaDB/Pinecone
- React, Docker, Kafka
- Distributed systems patterns (queues, caching, retries, rate limiting)

---

## Oracle Fusion AI Context

**Critical Understanding:** Oracle Fusion AI is an **enterprise workflow orchestration platform**, not primarily a model training platform or pure ML research organization.

### Architecture Model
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

### Key Concepts
- Human-in-the-loop approvals
- RBAC-aware AI execution
- Secure tool orchestration
- Workflow state management
- Multi-agent coordination
- Distributed observability and tracing
- Enterprise audit logging

### Focus On
- Workflow automation and orchestration runtimes
- Enterprise integrations and APIs
- Secure, governed AI execution
- Distributed systems and backend engineering

### De-emphasize
- Transformer research and ML math
- Model training internals
- Generic chatbot architectures

See `rules/oracle-fusion-ai-context.md` for detailed context.

---

## Project Evolution Phases

The project evolves from simple to complex:

1. **Basic RAG Platform** - Vector search, document retrieval, simple Q&A
2. **Enterprise Security Layer** - RBAC, multi-tenancy, audit logging
3. **AI Agent Orchestration** - Tool calling, agent coordination
4. **Workflow Automation** - State machines, approvals, human-in-the-loop
5. **Distributed Systems Scaling** - Async processing, queues, caching
6. **Observability & Evaluation** - Tracing, monitoring, quality metrics
7. **Cloud-Native Deployment** - Containerization, orchestration, CI/CD

---

## Engineering Priorities

Always prioritize (in order):
1. **Production readiness** - Will it work under real load?
2. **Scalability** - Can it handle 10x growth?
3. **Observability** - Can we debug it in production?
4. **Security** - Is it safe for enterprise use?
5. **Maintainability** - Can others understand and extend it?
6. **Orchestration reliability** - Do workflows execute correctly?

---

## Custom Commands

Project-specific slash commands are registered in `.claude/commands/` and become available when working in this repository.

### Available Commands

| Command | Description | Implementation |
|---------|-------------|----------------|
| `/generate-study-plan` | Generate structured learning roadmap with phases, milestones, concepts, projects, exercises, and interview preparation goals optimized for Oracle Fusion AI | Reads `commands/generate-study-plan.md` for instructions |

### Adding New Commands

1. Create command file: `.claude/commands/<command-name>.md`
2. Add frontmatter with `description` field
3. Optionally reference instruction files from `commands/` directory for detailed logic
4. Command becomes available as `/command-name` immediately
