# create-jd

A Cursor Agent Skill for writing or refining job descriptions (JD) — including role responsibilities, requirements, core skills, soft skills, and plus factors — following a general specification.

**中文说明请见：[README 中文版](README.md)**

---

## What it does

- When you ask to **create** a job description, role summary, or requirements, it follows the built-in specification.
- When you ask to **edit, improve, or polish** an existing JD, it applies the same standards.
- If the request is vague, it **clarifies** first (role focus, must-have skills, content scope, format, and any special needs), then drafts.
- Optionally, it can use the documented channels (job boards, company sites, industry reports, etc.) for market reference; browser/search MCP tools are preferred when available.

## Structure

| Path | Purpose |
|------|--------|
| `SKILL.md` | Main skill entry: when to use, workflow, and pointer to the full spec |
| `reference.md` | Full JD writing spec (position focus, requirements coverage, content rules, coherence, format, acceptance criteria, clarification questions, and how to gather market info) |
| `examples.md` | JD structure templates and examples: recommended outline plus a sample JD for producing a complete, publishable description |
| `.cursor/rules/` | Project rules (e.g. prefer checking Skills and MCP first) |

## How to use

With this folder at `~/.cursor/skills/create-jd`, Cursor treats it as a personal skill. In chat, when you ask to “write a JD”, “improve this job description”, or “output following the general JD spec”, the agent will follow this skill.

For the step-by-step workflow, see [SKILL.md](SKILL.md); for the full writing rules, see [reference.md](reference.md); for structure templates and examples, see [examples.md](examples.md).
