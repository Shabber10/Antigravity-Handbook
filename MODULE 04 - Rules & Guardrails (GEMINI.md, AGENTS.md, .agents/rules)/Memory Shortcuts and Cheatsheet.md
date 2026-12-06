# ⚡ Module 04 - Memory Shortcuts & Self-Check Q&A

> **Core Takeaway:** Configure persistent engineering standards, security boundaries, and token budgets without bloating your context window.

## Self-Check Q&A
**Q1. What happens if YAML frontmatter uses `alwaysOn` instead of `always_on`?**
- *Answer:* Antigravity requires lowercase `always_on`; invalid camelCase keys can cause the rule to be ignored.

**Q2. Why keep global rules under the 20,000-token budget?**
- *Answer:* Exceeding the budget forces Antigravity to demote large rules into summaries, weakening enforcement.
