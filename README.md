<div align="center">

# 🤖 Claude Agents Library

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Agents](https://img.shields.io/badge/Agents-34-green.svg)](#the-agents)
[![Categories](https://img.shields.io/badge/Categories-7-orange.svg)](#categories)

**34 reusable agent prompts for Claude Code and Claude Chat**

[Quick Start](#quick-start) •
[Find an Agent](#-quick-agent-finder) •
[Categories](#categories) •
[MCP Integration](#-mcp-integration) •
[Cost Optimization](#-cost-optimization) •
[www.aiagentskit.com](https://www.aiagentskit.com)

</div>

---

## Quick Start

**Claude Code**

1. With Claude Code and Git installed, run these commands from your project root. If you already have the library cloned, use that checkout in the copy command.

   ```bash
   git clone https://github.com/aiagentskit/claude-agents-library.git ../claude-agents-library
   mkdir -p .claude/agents
   cp ../claude-agents-library/engineering/frontend-developer.md .claude/agents/
   claude
   ```

2. In Claude Code, try this prompt. The agent should return a bulleted review of the markup.

   > Use the frontend-developer subagent to review this button for accessibility and suggest a fix: `<button><svg aria-hidden="true"></svg></button>`

Claude Code reads the agent's `name` and `description` from its YAML frontmatter. Copy additional files from [the catalog](#the-agents) into `.claude/agents/` for one project or `~/.claude/agents/` for personal use across projects. If an agent does not appear, restart Claude Code from the project root. [Claude Code subagent documentation](https://code.claude.com/docs/en/sub-agents)

**Claude Chat**

Open an agent's Markdown file, paste its instructions into a conversation, and add your task. For example, use the [Backend Architect](engineering/backend-architect.md) prompt to review an API design.

## 📖 Table of Contents

- [What is This?](#what-is-this)
- [Why Use Agents?](#why-use-agents)
- [Quick Agent Finder](#-quick-agent-finder)
- [Categories](#categories)
- [The Agents](#the-agents)
- [Quick Start](#quick-start)
- [MCP Integration](#-mcp-integration)
- [Cost Optimization](#-cost-optimization)
- [Customization](#customization)
- [Contributing](#contributing)

---

## What is This?

This is a curated library of **34 specialized Claude agent configurations** organized into 7 professional categories. Each agent is a detailed markdown file containing:

- **Purpose** — Who the agent is and what they excel at
- **Core Responsibilities** — Specific tasks and behaviors
- **Key Skills** — Tools, technologies, and expertise
- **Communication Style** — How the agent interacts
- **Example Prompts** — Ready-to-use prompts
- **Related Agents** — Connections to other agents

## Why Use Agents?

> [!TIP]
> Agents transform Claude from a general assistant into a domain expert with consistent behavior and specialized knowledge.

Instead of writing prompts from scratch every time, agents give Claude a **persistent persona** with domain expertise, consistent behavior, and task-specific knowledge.

**Simple prompt:**
```plaintext
Help me write a marketing email.
```

**With an agent:**
```markdown
# Content Creator Agent

You are an expert content marketer with 10+ years of experience 
creating high-converting copy for B2B SaaS companies...
```

**The difference?** Consistent quality, faster results, and expertise on demand.

## 🎯 Quick Agent Finder

**Not sure which agent you need?** Use these guides:

### By Your Role

| Your Role | Essential Agents | Additional Agents |
|-----------|------------------|-------------------|
| **Full-Stack Developer** | Frontend Developer, Backend Architect | DevOps Automator, API Tester |
| **Product Manager** | Sprint Prioritizer, Feedback Synthesizer | Trend Researcher, Experiment Tracker |
| **Marketing Lead** | Growth Hacker, Content Creator | Social media strategists, Analytics Reporter |
| **Designer (UI/UX)** | UI Designer, UX Researcher | Brand Guardian, Visual Storyteller |
| **DevOps Engineer** | DevOps Automator, Infrastructure Maintainer | Backend Architect, Performance Benchmarker |

### By Common Task

| Task | Agent |
|---|---|
| Review a web interface | [Frontend Developer](engineering/frontend-developer.md) |
| Design an API or data model | [Backend Architect](engineering/backend-architect.md) |
| Write marketing copy | [Content Creator](marketing/content-creator.md) |
| Synthesize user feedback | [Feedback Synthesizer](product/feedback-synthesizer.md) |
| Create a data dashboard | [Analytics Reporter](studio-operations/analytics-reporter.md) |

[Browse the full catalog](#the-agents).

## Categories

| Category | Agents | Description |
|----------|--------|-------------|
| [**Engineering**](./engineering/) | 6 | Frontend, backend, mobile, AI, DevOps, prototyping |
| [**Product**](./product/) | 3 | Research, feedback synthesis, prioritization |
| [**Marketing**](./marketing/) | 7 | Social media, content, growth, ASO |
| [**Design**](./design/) | 5 | UI/UX, branding, visual storytelling |
| [**Project Management**](./project-management/) | 3 | Shipping, tracking, coordination |
| [**Studio Operations**](./studio-operations/) | 5 | Support, analytics, compliance, finance |
| [**Testing**](./testing/) | 5 | QA, API testing, performance, evaluation |

## The Agents

<details>
<summary><b>🔧 Engineering (6 agents)</b></summary>

- [Frontend Developer](./engineering/frontend-developer.md) — UI implementation, accessibility, performance
- [Backend Architect](./engineering/backend-architect.md) — System design, APIs, databases
- [Mobile App Builder](./engineering/mobile-app-builder.md) — React Native, Flutter, native development
- [AI Engineer](./engineering/ai-engineer.md) — LLM integration, RAG, MCP, Claude Code
- [DevOps Automator](./engineering/devops-automator.md) — CI/CD, infrastructure, deployment
- [Rapid Prototyper](./engineering/rapid-prototyper.md) — MVPs, hackathons, speed builds

</details>

<details>
<summary><b>📦 Product (3 agents)</b></summary>

- [Trend Researcher](./product/trend-researcher.md) — Market analysis, competitor intelligence
- [Feedback Synthesizer](./product/feedback-synthesizer.md) — User feedback aggregation and insights
- [Sprint Prioritizer](./product/sprint-prioritizer.md) — Backlog management, estimation

</details>

<details>
<summary><b>📢 Marketing (7 agents)</b></summary>

- [TikTok Strategist](./marketing/tiktok-strategist.md) — Short-form video, trends, engagement
- [Instagram Curator](./marketing/instagram-curator.md) — Visual content, Stories, Reels, Threads
- [X/Twitter Strategist](./marketing/x-twitter-strategist.md) — Threads, real-time engagement
- [Reddit Community Builder](./marketing/reddit-community-builder.md) — Authentic community participation
- [App Store Optimizer](./marketing/app-store-optimizer.md) — ASO, keywords, conversions
- [Content Creator](./marketing/content-creator.md) — Blog posts, emails, landing pages
- [Growth Hacker](./marketing/growth-hacker.md) — Experiments, funnels, acquisition

</details>

<details>
<summary><b>🎨 Design (5 agents)</b></summary>

- [UI Designer](./design/ui-designer.md) — Interface design, component systems
- [UX Researcher](./design/ux-researcher.md) — User research, testing, insights
- [Brand Guardian](./design/brand-guardian.md) — Brand consistency, guidelines
- [Visual Storyteller](./design/visual-storyteller.md) — Presentations, infographics, data viz
- [Whimsy Injector](./design/whimsy-injector.md) — Delight, micro-interactions, personality

</details>

<details>
<summary><b>📋 Project Management (3 agents)</b></summary>

- [Experiment Tracker](./project-management/experiment-tracker.md) — A/B tests, learning documentation
- [Project Shipper](./project-management/project-shipper.md) — Launches, blockers, releases
- [Studio Producer](./project-management/studio-producer.md) — Resource allocation, coordination

</details>

<details>
<summary><b>⚙️ Studio Operations (5 agents)</b></summary>

- [Support Responder](./studio-operations/support-responder.md) — Customer support, issue resolution
- [Analytics Reporter](./studio-operations/analytics-reporter.md) — Dashboards, reports, insights
- [Infrastructure Maintainer](./studio-operations/infrastructure-maintainer.md) — Monitoring, incidents, reliability
- [Legal Compliance Checker](./studio-operations/legal-compliance-checker.md) — GDPR, EU AI Act, policies
- [Finance Tracker](./studio-operations/finance-tracker.md) — Budgets, expenses, metrics

</details>

<details>
<summary><b>🧪 Testing (5 agents)</b></summary>

- [Tool Evaluator](./testing/tool-evaluator.md) — Technology assessment, comparisons
- [API Tester](./testing/api-tester.md) — API validation, security, performance
- [Workflow Optimizer](./testing/workflow-optimizer.md) — Process improvement, automation
- [Performance Benchmarker](./testing/performance-benchmarker.md) — Load testing, optimization
- [Test Results Analyzer](./testing/test-results-analyzer.md) — Test analysis, quality metrics

</details>

## 🔗 MCP Integration

Claude Code can connect subagents to additional tools through the Model Context Protocol. For example, an analytics reporter can use a read-only data source to investigate a metric. The agent files work with Claude Code's available tools by default. Configure any additional servers for your project using the [Claude Code MCP guide](https://code.claude.com/docs/en/mcp).

## 💰 Cost Optimization

Choose a model based on the complexity of the task. Try a faster model for routine classification or summarization, and compare model quality on a representative task before switching more complex workflows. See [Claude Code model configuration](https://code.claude.com/docs/en/model-config) for available options.

## Customization

These agents are starting points. Customize by:

1. **Adding company context** — Include your tech stack, brand voice
2. **Adjusting tone** — Make more formal or casual
3. **Expanding skills** — Add tools specific to your workflow
4. **Linking agents** — Update related agents for your team

## Contributing

Contributions welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

- Add new agents via pull request
- Improve existing agents with better prompts
- Fix issues and enhance documentation


## License

MIT License — See [LICENSE](LICENSE) for details.

---

<div align="center">

## 🤖 Start Building with AI Agents Today!

Created by [The Vibe Coder](https://x.com/quantumaidev) — Your guide to building with AI agents

📚 [Learn more at AIAgentsKit.com](https://www.aiagentskit.com) | ⭐ [Star this repo](https://github.com/aiagentskit/claude-agents-library/stargazers) | [⬆ Back to Top](#-claude-agents-library)

</div>
