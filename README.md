# Awesome Bug Bounty Agent Skills

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of AI-agent skills, MCP servers, and toolkits for bug bounty hunting and security auditing. Built for the era where your first reviewer is an agent — every entry here is something an agent can actually load and run, not just read.

## Contents

- [Skill Bundles](#skill-bundles)
- [Security Audit Skills](#security-audit-skills)
- [MCP Security](#mcp-security)
- [Smart Contract Auditing](#smart-contract-auditing)
- [Recon & Automation](#recon--automation)
- [Methodology](#methodology)
- [Contributing](#contributing)

## Skill Bundles

- [bughunter-skills](https://github.com/rjrajput-web3/bughunter-skills) — 32 bug-bounty skills for AI agents covering hunt methodology, per-class hunting playbooks (IDOR, SSRF, XSS, GraphQL, JWT, OAuth, and more), evidence hygiene, and report writing.
- [anthropics/skills](https://github.com/anthropics/skills) — Anthropic's official skill examples and reference implementations; the format standard most agent skills follow.
- [obra/superpowers](https://github.com/obra/superpowers) — A large, battle-tested skill collection for coding agents; strong on workflow discipline.
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) — Production-grade engineering skills for AI coding agents.

## Security Audit Skills

- [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) — Cloudflare's security audit skill: structured codebase security review as a single installable skill.
- [mcp-security-audit-skill](https://github.com/rjrajput-web3/mcp-security-audit-skill) — Audit MCP servers for tool poisoning, prompt injection, egress, and auth flaws. Checklists + report template.
- [solidity-rounding-hunter](https://github.com/rjrajput-web3/solidity-rounding-hunter) — Foundry boundary-test toolkit + skill for rounding/precision bugs in DeFi contracts.

## MCP Security

- [awesome-mcp-security](https://github.com/Puliczek/awesome-mcp-security) — Curated MCP security resources: threat models, tooling, research.
- SlowMist MCP security checklist — practical hardening checklist for MCP deployments (search GitHub for the latest version).
- pipelock — egress firewall for AI agents; controls what agent traffic can leave the machine.

## Smart Contract Auditing

- [Pashov Audit Group skills](https://github.com/pashov) — Solidity audit skills and checklists from a top audit firm (see their repos for the current set).
- Foundry invariant testing — property-based testing for protocol invariants (`forge test` with invariant handlers).
- Slither / Aderyn — static analyzers; treat output as leads, verify manually.

## Recon & Automation

- [hexstrike-ai](https://github.com/0x4m4/hexstrike-ai) — MCP-based offensive-security automation framework; large tool surface for agents.
- nuclei — template-driven vulnerability scanner; pair with agent triage, never raw-submit its output.
- ffuf — fast web fuzzer for content/parameter discovery.

## Methodology

- **Scope first.** Read the program rules, in-scope assets, and known issues before running anything.
- **Tools are leads, not findings.** Every tool hit gets manual verification and a working PoC.
- **Mitigation hunt.** Before reporting, trace the full flow — if another layer already blocks the attack, there is no bug.
- **Duplicate check.** Search disclosed reports, audits, and known issues before writing.
- **Impact or it didn't happen.** Funds, data, or account takeover demonstrated — or don't submit.

## Contributing

PRs welcome. Entry rules:

1. Must be usable by an AI agent (skill file, MCP server, or agent-ready toolkit) — plain human-only tutorials belong elsewhere.
2. Link the canonical repo; one line on what it does and why it's good.
3. No dead links, no affiliate spam, no paywalled "skills".

## License

MIT.
