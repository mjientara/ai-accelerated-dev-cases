# AI-Accelerated Dev Cases

> Real-world case studies of AI-accelerated development — Auth0 migrations, MCP integrations, and more.

[![Author](https://img.shields.io/badge/Author-Marcel_Jientara-7C3AED?style=flat)](https://github.com/mjientara)
[![Substack](https://img.shields.io/badge/Read_more-Substack-FF6719?style=flat&logo=substack&logoColor=white)](https://mjientara.substack.com)

This repository documents real development projects where AI tooling (primarily Claude Code and MCP integrations) delivered measurable time compression. Every case study includes: the problem, the approach, the code, and the actual before/after timeline.

No synthetic examples. No hype. Just what actually happened.

---

## Case Studies

### ✅ Auth0 Migration — Enterprise Identity Overhaul
**Before:** Estimated 2–3 weeks of engineering work
**After:** Completed in under 1 hour with Claude Code
**Stack:** Node.js, Auth0, PostgreSQL, Claude Code

Key learnings:
- How to structure complex migration prompts
- When to let Claude write the boilerplate vs. when to take the wheel
- Auth0's Management API quirks that tripped up the AI (and how we corrected)

→ [Read the case study](./auth0-migration/)

---

### 🔄 Claude Cowork + Notion Integration — Replacing Enterprise Bloatware
**Before:** Microsoft Copilot + Google Workspace ($80+/user/month)
**After:** Notion + Claude Cowork (better results, lower cost)
**Stack:** Notion API, Claude, MCP, custom workflows

Key learnings:
- Why context window matters more than "AI assistant" features
- The specific Notion database structure that enables Claude to act as a true collaborator
- Workflows that took hours now take minutes

→ [Read the case study](./notion-claude-cowork/)

---

### 🚧 MCP Server — Twitter/X Integration (Coming soon)
Building a production-grade MCP server for Twitter/X that handles rate limits, auth, and streaming.

---

## Structure

```
/
├── auth0-migration/
│   ├── README.md           # Full case study writeup
│   ├── before/             # Original code/approach
│   ├── after/              # AI-generated output (sanitized)
│   └── prompts.md          # The actual prompts used
├── notion-claude-cowork/
│   ├── README.md
│   ├── notion-schema/      # Database templates
│   └── workflows/          # Step-by-step workflow docs
└── template/
    └── CASE-STUDY-TEMPLATE.md
```

---

## Contributing a case study

Have a real example of AI-accelerated development? PRs welcome.

Format: follow `template/CASE-STUDY-TEMPLATE.md`. Requirements:
- Real project (not synthetic)
- Quantified before/after (time, cost, lines of code)
- Code samples or prompts included

---

## Related

- [notion-claude-workflows](https://github.com/mjientara/notion-claude-workflows) — the workflow templates referenced in the Notion case study
- [mcp-server-configs](https://github.com/mjientara/mcp-server-configs) — the MCP configs powering these integrations
- [Ahead by AI Design](https://mjientara.substack.com) — the essays these cases are excerpted from

---

*By [Marcel Jientara](https://github.com/mjientara) · Founder & CTO at [Alana AI](https://alana.ai)*
