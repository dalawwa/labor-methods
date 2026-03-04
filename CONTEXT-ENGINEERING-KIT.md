# Context Engineering Kit (CEK): A Deep-Dive Guide

> A research-backed plugin system for Claude Code that trades speed for reliability through quality gates, multi-agent orchestration, and LLM-as-Judge verification.

---

## What Is CEK?

The Context Engineering Kit is a curated collection of 12+ plugins that implement advanced prompt engineering techniques drawn from academic research. Unlike frameworks that focus on project planning (BMAD) or provide raw primitives (Native Claude Code), CEK focuses on one thing: **maximizing the quality and reliability of AI-generated code** through structured reasoning, quality gates, and multi-agent verification.

The core philosophy:

```
Intelligence is not the bottleneck. Context is.
```

CEK addresses this by carefully engineering what enters the model's context window at each step. Every plugin is designed to be token-efficient — preferring commands (loaded only when invoked) over skills (always in context) — and each implements patterns from peer-reviewed research papers.

| | |
|---|---|
| **Repo** | [NeoLabHQ/context-engineering-kit](https://github.com/NeoLabHQ/context-engineering-kit) |
| **License** | GPL-3.0 |
| **Compatibility** | Claude Code, Cursor, OpenCode, Antigravity, Gemini CLI |
| **Install** | `/plugin marketplace add NeoLabHQ/context-engineering-kit` |
| **Docs** | [cek.neolab.finance](https://cek.neolab.finance) |

---

## How It Works

CEK operates as a **plugin marketplace** for Claude Code. You add the marketplace once, then install only the plugins you need. Each plugin brings its own commands, agents, and skills — but nothing loads into your context until you actually use it.

### The Mental Model

```
Marketplace (registry of all plugins)
  └── Installed Plugins (chosen by you)
        └── Commands (invoked explicitly with /plugin:command)
        └── Agents (specialized sub-agents launched by commands)
        └── Skills (background knowledge, loaded into context)
```

### The Quality Gate Pipeline

The key differentiator is CEK's multi-phase verification. Every significant operation passes through quality gates:

```
1. Prompt / Task Description
   ↓
2. Multi-agent analysis (researcher, code-explorer, business-analyst)
   ↓
3. Specification generation (arc42-based, adjusted for LLMs)
   ↓
4. LLM-as-Judge evaluation (rubric-based scoring)
   ↓  ← fails? → refine and retry
5. Implementation by specialized developer agent
   ↓
6. Verification against rubrics
   ↓  ← fails? → fix and retry
7. Working code + documentation
```

At steps 4 and 6, an independent judge agent evaluates the output against predefined rubrics. If the score falls below threshold, the pipeline loops back. This is what makes CEK slower but more reliable than direct prompting.

---

## The Plugin Catalog

CEK ships with 12+ plugins organized into four categories. Install only what you need.

### Quality & Refinement

#### 1. Reflexion

Introduces feedback and self-refinement loops. The simplest plugin and a good starting point.

| Command | What It Does |
|---------|-------------|
| `/reflexion:reflect` | Self-critique of previous output with complexity triage |
| `/reflexion:memorize` | Extract insights and persist them to CLAUDE.md |
| `/reflexion:critique` | Multi-perspective review with debate and consensus |

Includes a hook that auto-triggers reflection when "reflect" appears in your prompts.

#### 2. Code Review

Multi-agent code review using six specialized reviewer agents.

| Command | What It Does |
|---------|-------------|
| `/code-review:review-local-changes` | Review uncommitted local changes |
| `/code-review:review-pr` | Review a pull request |

**Specialized agents:** bug-hunter, code-quality-reviewer, contracts-reviewer, historical-context-reviewer, security-auditor, test-coverage-reviewer.

Each agent reviews the code from its specific perspective, then results are synthesized into a unified review.

#### 3. Kaizen

Continuous improvement using Lean/Japanese quality practices.

Provides root cause analysis via Five Whys, Cause-Effect Analysis (Fishbone diagrams), and PDCA (Plan-Do-Check-Act) cycles. Useful for investigating recurring issues or optimizing workflows.

### Development Workflows

#### 4. Spec-Driven Development (SDD)

The flagship plugin. A complete specification-to-implementation pipeline with 8 specialized agents.

| Command | What It Does |
|---------|-------------|
| `/sdd:add-task` | Create a task template in `.specs/tasks/draft/` |
| `/sdd:plan` | Multi-phase analysis producing a refined specification |
| `/sdd:implement` | Generate working code from the specification |
| `/sdd:create-ideas` | Generate diverse ideas using verbalized sampling |
| `/sdd:brainstorm` | Refine vague ideas through collaborative dialogue |

**The SDD workflow:**

```
/sdd:add-task "Add JWT auth middleware"
  → creates .specs/tasks/draft/add-jwt-auth-middleware.feature.md

/sdd:plan
  → researcher analyzes dependencies and best practices
  → code-explorer maps existing codebase patterns
  → business-analyst refines requirements
  → software-architect designs components
  → tech-lead decomposes into steps with risk analysis
  → team-lead plans parallel execution
  → qa-engineer defines verification rubrics
  → task moves to .specs/tasks/todo/

/clear  (reset context between planning and implementation)

/sdd:implement @.specs/tasks/todo/add-jwt-auth-middleware.feature.md
  → developer agent implements with TDD
  → verification against qa-engineer's rubrics
  → task moves to .specs/tasks/done/
```

**Key flags:**
- `--refine` — Re-run planning after making corrections to the spec
- `--human-in-the-loop` — Pause for developer approval at each phase
- `--continue` — Resume after context compaction or session restart

SDD uses the arc42 specification standard (adjusted for LLM capabilities) and aims for high reliability through multi-phase quality gates on production projects.

#### 5. Test-Driven Development (TDD)

Systematic test coverage with anti-pattern detection.

| Command | What It Does |
|---------|-------------|
| `/tdd:write-tests` | Add test coverage for local changes |
| `/tdd:fix-tests` | Fix failing tests after refactoring |

Includes skills with TDD best practices and common testing anti-patterns to avoid.

#### 6. Subagent-Driven Development (SADD)

Multi-agent orchestration patterns for complex tasks.

| Command | What It Does |
|---------|-------------|
| `/sadd:launch-sub-agent` | Launch a focused agent with Zero-shot CoT and self-critique |
| `/sadd:do-and-judge` | Execute with independent verification and retry loop |
| `/sadd:do-in-parallel` | Execute tasks across multiple targets simultaneously |
| `/sadd:do-in-steps` | Sequential sub-agent orchestration |
| `/sadd:do-competitively` | Competitive generation with multi-judge evaluation |
| `/sadd:tree-of-thoughts` | Systematic solution space exploration |
| `/sadd:judge-with-debate` | Multi-judge debate with consensus |
| `/sadd:judge` | LLM-as-Judge with structured rubrics |

This plugin gives you fine-grained control over multi-agent patterns: supervisor, peer-to-peer, and hierarchical architectures.

#### 7. Domain-Driven Development (DDD)

Code quality patterns using Clean Architecture and SOLID principles.

| Command | What It Does |
|---------|-------------|
| `/ddd:setup-code-formatting` | Add formatting rules and architecture principles to CLAUDE.md |

Includes a software-architecture skill covering architectural patterns and design principles.

### Reasoning & Analysis

#### 8. First Principles Framework (FPF)

Structured hypothesis-driven reasoning using the ADI cycle (Abduction-Deduction-Induction).

| Command | What It Does |
|---------|-------------|
| `/fpf:propose-hypotheses` | Full cycle from hypothesis generation to decision |
| `/fpf:status` | Show current phase and hypothesis counts |
| `/fpf:query` | Search knowledge base with assurance scoring |
| `/fpf:decay` | Manage evidence freshness over time |
| `/fpf:actualize` | Reconcile knowledge with codebase changes |
| `/fpf:reset` | Archive session and start fresh |

**How FPF works:**

```
L0 (Conjecture)    → hypotheses generated, unverified
L1 (Substantiated) → passed logical consistency checks
L2 (Corroborated)  → validated by empirical evidence
Invalid            → failed verification
```

FPF computes an effective reliability score (R_eff) using the weakest-link principle: a hypothesis is only as reliable as its weakest supporting evidence.

**Warning:** FPF loads approximately 600k tokens of specification. It uses a Sonnet subagent to manage cost. Best reserved for genuinely complex architectural decisions, not routine coding tasks.

### Developer Tools

#### 9. Git

Streamlined Git operations and advanced worktree workflows.

| Command | What It Does |
|---------|-------------|
| `/git:commit` | Conventional commits with emoji formatting |
| `/git:create-pr` | GitHub CLI-based PR creation |
| `/git:analyze-issue` | Generate technical specs from GitHub issues |
| `/git:load-issues` | Save all open issues as markdown files |
| `/git:create-worktree` | Parallel development with auto dependency install |
| `/git:compare-worktrees` | Compare files between worktrees |
| `/git:merge-worktree` | Selective merge between worktrees |

#### 10. Customaize Agent

Tools for writing and refining Claude Code skills, commands, and hooks. Includes Anthropic Best Practices and Agent Persuasion Principles.

| Command | What It Does |
|---------|-------------|
| `/customaize-agent:create-hook` | Set up automated testing and quality check hooks |

Useful for building your own plugins or extending existing workflows.

#### 11. Docs

Project analysis and documentation generation.

Helps with writing and refining technical documentation, README files, and API guides.

#### 12. Tech Stack / MCP

Two utility plugins that configure project-specific settings.

- **Tech Stack** — Adds language/framework-specific best practices to CLAUDE.md (e.g., `/tech-stack:add-typescript-best-practices`)
- **MCP** — Sets up well-known MCP (Model Context Protocol) server integrations (e.g., `/mcp:setup-context7-mcp`)

---

## Key Concepts

### Chain of Thought (CoT)

Structured reasoning templates that force step-by-step decomposition. CEK uses both Zero-shot CoT ("think step by step") and Few-shot CoT (with examples), tailored per agent and task type. This enables isolated sub-agents to implement steps independently because each step is sufficiently detailed.

### Tree of Thoughts

Systematic exploration of a solution space. Instead of committing to the first approach, the model generates multiple candidate solutions, evaluates each, prunes unpromising branches, and synthesizes the best path forward. Available via `/sadd:tree-of-thoughts`.

### MAKER Pattern

An agent reliability pattern from the paper "Solving a Million-Step LLM Task with Zero Errors" (arXiv:2511.09030). Three principles:

1. **Clean-state agent launches** — Each sub-agent starts fresh, preventing context accumulation errors
2. **Filesystem-based memory** — Intermediate results stored in files, not in the context window
3. **Multi-agent voting** — Critical decisions validated by multiple independent agents

### LLM-as-Judge

Instead of trusting that output is correct, CEK uses an independent judge agent to evaluate results against predefined rubrics. The judge scores output on specific criteria (correctness, completeness, adherence to patterns) and can reject work that falls below threshold, triggering a retry.

Based on the paper "Judging LLM-as-a-Judge" (arXiv:2306.05685).

### Quality Gates

Multi-stage verification checkpoints throughout the pipeline. If any gate fails, the workflow loops back to the previous stage for correction. This prevents low-quality output from propagating forward — catching issues early when they are cheap to fix.

### Human-in-the-Loop

CEK operates autonomously by default but supports human feedback at every phase via the `--human-in-the-loop` flag. Research shows that human feedback is the most effective way to improve results. The `--refine` flag lets you correct a generated specification and re-run planning.

### Context Isolation

Each sub-agent runs in a fresh context window, separate from the main session. This prevents "context rot" — the gradual degradation of output quality as the context window fills with irrelevant information from earlier steps.

---

## Installation & Setup

### Requirements

- **Claude Code** installed (the official Anthropic CLI)
- No other dependencies — CEK is purely prompt-based
- For alternative tools: Cursor, OpenCode, Antigravity, or Gemini CLI also work via `npx skills`

### Install via Claude Code

```bash
# Launch Claude Code
claude

# Add the CEK marketplace (downloads metadata, installs nothing)
/plugin marketplace add NeoLabHQ/context-engineering-kit

# Verify — list available plugins
/plugin

# Install specific plugins
/plugin install reflexion@NeoLabHQ/context-engineering-kit
/plugin install code-review@NeoLabHQ/context-engineering-kit
/plugin install sdd@NeoLabHQ/context-engineering-kit
/plugin install git@NeoLabHQ/context-engineering-kit
```

### Install via npx (Cursor, OpenCode, etc.)

```bash
npx skills add NeoLabHQ/context-engineering-kit

# Or via OpenSkills
npx openskills install NeoLabHQ/context-engineering-kit
npx openskills sync
```

### Directory Structure After Installation

CEK creates and uses several directories in your project:

```
your-project/
  .specs/
    tasks/
      draft/        → initial task prompts (created by /sdd:add-task)
      todo/         → refined specs ready to implement (after /sdd:plan)
      in-progress/  → tasks currently being implemented
      done/         → completed tasks
  .claude/
    commands/       → custom commands added by plugins
    skills/         → skills loaded by plugins
    agents/         → sub-agent definitions
  .claude-plugin/   → plugin configuration
  .fpf/             → FPF session data (if using First Principles Framework)
  CLAUDE.md         → project memory (updated by reflexion, tech-stack, ddd plugins)
```

### Keeping Plugins Updated

```bash
# Refresh marketplace to get latest versions
/plugin marketplace update NeoLabHQ/context-engineering-kit

# Remove a plugin you no longer need
/plugin uninstall <plugin-name>
```

---

## Configuration & Customization

### Token Efficiency

CEK is designed around token efficiency. Key principles:

- **Install only what you need** — Each plugin adds to your context footprint
- **Commands over skills** — Commands load only when invoked; skills populate every session
- **Context clearing** — Run `/clear` between heavy phases (e.g., between `/sdd:plan` and `/sdd:implement`)

### SDD Customization

The SDD plugin supports several customization options:

- **Task dependencies** — Add `depends_on: [other-task-name]` in task frontmatter
- **Model selection** — Use `/model sonnet[1m]` to reduce context compaction frequency
- **Refinement flags** — `--refine` for iterative spec improvement, `--human-in-the-loop` for phase-by-phase approval
- **Continuation** — `--continue` to resume after context compaction or session restart

### Project Constitution

Set up project-wide principles using the SDD setup command:

```bash
/sdd:00-setup Use NestJS, follow SOLID and Clean Architecture
```

This writes core architectural principles and technology decisions to your CLAUDE.md.

### Adding Tech Stack Best Practices

```bash
/tech-stack:add-typescript-best-practices
```

This appends language-specific guidelines to CLAUDE.md so all subsequent agent interactions follow your stack's conventions.

---

## Common Workflows

### Workflow 1: Feature Implementation with SDD

The most comprehensive workflow. Use for non-trivial features in established codebases.

```
Step 1: Create task
  /sdd:add-task "Implement user notification preferences with email and push support"

Step 2: Plan (multi-agent analysis)
  /sdd:plan
  → Wait for all 7 agents to complete their analysis
  → Review the generated specification
  → Optionally: edit the spec, then /sdd:plan --refine

Step 3: Clear context
  /clear

Step 4: Implement
  /sdd:implement @.specs/tasks/todo/implement-user-notification-preferences.feature.md
  → Developer agent implements with TDD
  → Quality gates verify the implementation

Step 5: Ship
  /git:commit
  /git:create-pr
```

### Workflow 2: Quick Quality Check

For smaller changes where full SDD is overkill.

```
Step 1: Make your changes normally

Step 2: Reflect on quality
  /reflexion:reflect

Step 3: Review code
  /code-review:review-local-changes

Step 4: Persist learnings
  /reflexion:memorize

Step 5: Commit
  /git:commit
```

### Workflow 3: Architectural Decision

When you need to choose between competing approaches.

```
Step 1: Generate hypotheses
  /fpf:propose-hypotheses "How should we implement caching for the API layer?"

Step 2: Review evidence and scores
  /fpf:status

Step 3: Make decision based on R_eff scores
  → FPF presents ranked hypotheses with computed reliability

Step 4: Persist the decision rationale
  /reflexion:memorize
```

### Workflow 4: Parallel Task Execution

When you have multiple independent tasks.

```
Step 1: Use SADD for parallel execution
  /sadd:do-in-parallel "Add input validation to UserForm, ProfileForm, and SettingsForm"
  → Separate agents work on each form simultaneously

Step 2: Review results
  /code-review:review-local-changes
```

---

## Tradeoffs & Gotchas

### Honest Assessment

| Pros | Cons |
|------|------|
| Research-backed techniques (papers cited for every pattern) | Slower workflows due to multi-phase quality gates |
| Excels in complex, established codebases | 12+ plugins with many commands to learn |
| Human-in-the-loop at every phase | Can feel over-engineered for simple tasks |
| Quality gates catch errors early | Heavy token usage for verification loops |
| Works with multiple AI tools (not Claude-only) | Newer project, smaller community (~500 stars) |
| Codebase impact analysis identifies affected files | FPF plugin loads ~600k tokens |
| Granular install — only load what you use | GPL-3.0 license (copyleft) |
| Token-efficient architecture (commands > skills) | Requires context clearing between phases |

### Common Gotchas

1. **Don't skip `/clear` between plan and implement.** The planning phase fills context with analysis artifacts. A clean context gives implementation agents significantly better results.

2. **FPF is not for routine decisions.** Its 600k token footprint makes it expensive. Reserve it for genuinely complex architectural choices where you need auditable reasoning.

3. **SDD works better in established codebases.** The codebase impact analysis phase adds the most value when there are existing patterns to follow. For greenfield projects, simpler approaches may be faster.

4. **Install plugins incrementally.** Start with Reflexion and Code Review. Add SDD when you need it. Don't install all 12 on day one.

5. **Context compaction breaks workflows.** If Claude compacts context mid-workflow, close the terminal and resume with `--continue` rather than continuing in degraded context.

6. **Complex tasks may take hours.** SDD's autonomous mode can run for 30 minutes to several hours depending on task complexity. The docs recommend tools like `ralph-loop` to keep sessions alive for long-running tasks.

---

## CEK vs BMAD vs Native Claude Code

| Dimension | CEK | BMAD | Native Claude Code |
|-----------|-----|------|--------------------|
| **Philosophy** | Research-backed quality gates | Full agile team simulation | DIY with primitives |
| **Complexity** | Medium-High | High | Medium |
| **Planning phase** | Multi-agent spec generation | 4-phase strategic planning | Manual (plan mode + skills) |
| **Agent count** | 8 SDD agents + 6 review agents | 21+ role-based personas | Custom (you build them) |
| **Quality assurance** | LLM-as-Judge at every phase | QA agent + versioned artifacts | Hooks + tests (you configure) |
| **Best codebase type** | Complex/established | Any (strongest at enterprise) | Any |
| **Token overhead** | Medium (commands load on demand) | High (large planning docs) | Low (only what you add) |
| **Learning curve** | Moderate (start with 2-3 plugins) | Steep (21+ personas, 4 phases) | Low-Moderate (native features) |
| **Human involvement** | Optional per-phase (`--human-in-the-loop`) | Required at phase transitions | Fully manual |
| **LLM lock-in** | Low (works with multiple tools) | Low (works with multiple LLMs) | High (Claude Code only) |
| **Community** | ~500 stars, growing | ~37k stars, mature | N/A (built into Claude Code) |
| **Install** | Plugin marketplace | `npx bmad-method install` | Nothing to install |

### When to Use Which

```
Correctness is critical, bugs are expensive    → CEK
Full audit trail, compliance, governance       → BMAD
Maximum flexibility, minimal overhead          → Native Claude Code
Complex existing codebase, need impact analysis → CEK
Greenfield project with full team simulation   → BMAD
Quick feature in a small project               → Native Claude Code
```

---

## When to Use CEK

CEK is the right choice when:

- **Correctness matters more than speed.** Fintech, healthcare, infrastructure — domains where bugs are expensive.
- **You're working in a complex, established codebase.** The codebase impact analysis in SDD planning identifies affected files and existing patterns, reducing the chance of introducing inconsistencies.
- **You want research-backed methodology.** Every pattern in CEK cites a peer-reviewed paper. If your team values evidence-based engineering practices, CEK provides that foundation.
- **You need auditable decision-making.** The FPF plugin creates explicit audit trails for architectural decisions, with computed reliability scores.
- **You're willing to trade speed for reliability.** CEK's quality gates add overhead. If your priority is shipping fast, simpler approaches (Native Claude Code, Spec Kit) may be better.

CEK is probably **not** the right choice when:

- You're building a quick prototype or MVP
- Your project is small and simple
- You want the fastest possible development speed
- You're new to AI-assisted development (start with Native Claude Code first)

---

## Getting Started

### Step 1: Install the Marketplace

```bash
claude
/plugin marketplace add NeoLabHQ/context-engineering-kit
```

### Step 2: Start with Two Plugins

Begin with Reflexion (simplest) and Code Review (immediate value):

```bash
/plugin install reflexion@NeoLabHQ/context-engineering-kit
/plugin install code-review@NeoLabHQ/context-engineering-kit
```

### Step 3: Try Reflexion

Make a change to your code, then:

```bash
/reflexion:reflect
```

See how Claude critiques its own output and produces an improved version.

### Step 4: Try Code Review

```bash
/code-review:review-local-changes
```

Watch six specialized agents review your code from different perspectives (bugs, security, quality, tests, contracts, history).

### Step 5: When Ready, Add SDD

When you have a non-trivial feature to build:

```bash
/plugin install sdd@NeoLabHQ/context-engineering-kit
/sdd:add-task "Your feature description here"
/sdd:plan
/clear
/sdd:implement @.specs/tasks/todo/your-task.feature.md
```

### Step 6: Explore Further

- Add `/git:commit` and `/git:create-pr` for streamlined git workflows
- Try `/sadd:do-competitively` for tasks where you want multiple competing solutions
- Use `/fpf:propose-hypotheses` for complex architectural decisions
- Run `/reflexion:memorize` periodically to build up your project's CLAUDE.md knowledge base

---

## Resources

### Official

- [CEK GitHub Repository](https://github.com/NeoLabHQ/context-engineering-kit)
- [CEK Documentation](https://cek.neolab.finance)
- [CEK SDD Detailed Guide](https://github.com/NeoLabHQ/context-engineering-kit/tree/main/docs/plugins/sdd)

### Research Papers Referenced by CEK

- [Chain of Thought Prompting](https://arxiv.org/abs/2201.11903) — Step-by-step reasoning
- [Tree of Thoughts](https://arxiv.org/abs/2305.10601) — Solution space exploration
- [Solving a Million-Step LLM Task with Zero Errors](https://arxiv.org/abs/2511.09030) — MAKER pattern
- [LLM-as-a-Judge](https://arxiv.org/abs/2306.05685) — Output evaluation patterns
- [Multi-Agent Debate](https://arxiv.org/abs/2305.14325) — Multi-perspective accuracy
- [Chain-of-Verification](https://arxiv.org/abs/2309.11495) — Hallucination reduction
- [Constitutional AI](https://arxiv.org/abs/2212.08073) — Principle-defined agent behavior
- [Verbalized Sampling](https://arxiv.org/abs/2510.01171) — Diverse idea generation

### Related Deep-Dives

- [METHODS.md](METHODS.md) — Overview of all 7 agentic AI methods
- [NATIVE-CLAUDE-CODE-GUIDE.md](NATIVE-CLAUDE-CODE-GUIDE.md) — Building custom workflows with Claude Code's native features
