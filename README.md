# The Claude Way of Coding

Practical patterns for working with Claude Code, Cowork, Skills, and
multi-agent workflows — how to actually use these tools well, not just
what they are. Grounded in hands-on use, cross-linked to the deeper
technical references worth reading alongside this.

## 🏁 Start Here
- [Why "Just Start Typing" Is the Wrong First Move](./start-here/why-just-start-typing-is-wrong.md) — most people open Claude Code and start prompting without setup; this is about the setup that actually pays off
- [Claude Code vs Cowork vs Claude.ai — Which Tool for Which Job](./start-here/claude-code-vs-cowork-vs-claude-ai.md)

## ⌨️ Claude Code Fundamentals
- [Setting Up a Project for Claude Code](./claude-code/setting-up-a-project.md)
- [Writing Effective Prompts for Coding Tasks](./claude-code/writing-effective-prompts.md)
- [When to Let Claude Drive vs When to Take the Wheel](./claude-code/when-to-let-claude-drive.md)
- [Reviewing AI-Generated Code Like It's a Junior Engineer's PR](./claude-code/reviewing-ai-generated-code.md) — the mindset shift that actually matters
- [Common Failure Modes and How to Recover](./claude-code/common-failure-modes.md)

## 🧩 Skills
- [What Skills Actually Are](./skills/what-skills-actually-are.md) — reusable instruction sets Claude reads before acting on a task type
- [Writing Your Own Skill](./skills/writing-your-own-skill.md)
- [Skills vs Just Writing a Longer Prompt](./skills/skills-vs-longer-prompts.md) — when the overhead of a skill file is actually worth it

## 🤝 Cowork
- [Cowork for Non-Dev Knowledge Work](./cowork/cowork-for-non-dev-work.md)
- [Delegating a Multi-Step Task Well](./cowork/delegating-a-multi-step-task-well.md)
- [What Cowork Is Good At vs Where It Struggles](./cowork/what-cowork-is-good-at.md)

## 🔌 MCP & Connectors
- [What MCP Actually Solves](./mcp/what-mcp-actually-solves.md)
- [Connecting Your Own Tools](./mcp/connecting-your-own-tools.md)

## 🤖 Sub-agents & Multi-Agent Patterns
- [When One Agent Isn't Enough](./multi-agent/when-one-agent-isnt-enough.md)
- [Context Isolation — Why Sub-agents Get Fresh Context](./multi-agent/context-isolation.md)

## 🛠️ Harness Engineering (deeper technical reference)
The concept of building the "harness" around a model — tools, permissions,
memory, task systems — rather than the model itself, explained in depth
in a sister project worth reading directly rather than duplicating here:
- [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) —
  17 progressive lessons on agent harness mechanics (tool dispatch,
  permissions, hooks, memory, subagents, MCP), each with runnable Python
  code. Worth reading start to finish if you want to understand *why*
  Claude Code is built the way it is, not just how to use it.
- [How This Repo Differs from That One](./harness-engineering/how-this-differs.md) —
  that repo teaches you to build a harness from scratch; this repo teaches
  you to use an existing one (Claude Code/Cowork) effectively day to day

## 📝 Prompts & Workflows Library
- [Prompt Patterns That Hold Up Across Tasks](./workflows/prompt-patterns-that-hold-up.md)
- [A Real Multi-File Refactor Workflow](./workflows/a-real-multi-file-refactor-workflow.md)

## 📇 References
- [shareAI-lab/learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) — harness engineering deep dive (see above)
- Anthropic's official docs: [docs.claude.com](https://docs.claude.com) — always the source of truth for current tool behavior, since this space moves fast

## 🤝 Contributing
See [CONTRIBUTING.md](./CONTRIBUTING.md).

## 📄 License
MIT
