# verify-before-asserting

A [Claude Code](https://claude.com/claude-code) / [Agent Skill](https://agentskills.io) — a discipline skill that stops the model asserting high-stakes facts (figures, thresholds, dates, citations, versions) from memory. Verify against an authoritative source first.

> Use before stating, relying on, or hardcoding an external fact where being wrong carries real cost — legal, financial, medical, safety, regulatory, security, or production-reliability. Prevents hallucinated figures and fabricated citations. Triggers on asserting a specific figure, threshold, rate, date, dosage, limit, config default, citation, version, or rule from memory.

## Install

```bash
git clone https://github.com/aidenhiew/verify-before-asserting.git ~/.claude/skills/verify-before-asserting
```

## Related

[`verify-au-tax-law`](https://github.com/AidenHiew/verify-au-tax-law) is a domain-specific instance of this skill for Australian tax/super law.

## License

[MIT](LICENSE)
