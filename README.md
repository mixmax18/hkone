# hkone

An AI agent skill (`SKILL.md`) for researching and extracting exploitation techniques, root causes, and bug bounty methodologies from disclosed [HackerOne Hacktivity](https://hackerone.com/hacktivity/overview) reports using adaptive search URLs.

## Features

- **Adaptive Hacktivity URLs:** Dynamically builds HackerOne Hacktivity queries based on vulnerability class (`ssrf`, `idor`, `graphql`, `oauth`, `race condition`, `xss`), CWE ID, program handle, sort order, and pagination.
- **Structured Technique Extraction:** Distills reports into actionable engineering/security details (vulnerability class & root cause, preconditions, core steps/payloads, and safe verification) rather than copying raw writeups.
- **Playbook & Skill Generation:** Can summarize findings for quick research or turn recurring patterns into new `SKILL.md` playbooks.

## Installation

### OpenCode / Antigravity

Clone or copy `SKILL.md` into your project's skills directory:

```bash
mkdir -p .opencode/skills/hkone
cp SKILL.md .opencode/skills/hkone/SKILL.md
```

Or install directly from GitHub:

```bash
npx skills add https://github.com/mixmax18/hkone
```

*(If you use both OpenCode and Antigravity, symlink `.agents/skills` to `../.opencode/skills` to avoid duplication.)*

## Usage

Invoke the skill in your AI coding assistant and specify the vulnerability class, CWE, or HackerOne program you want to research:

```text
$hkone find IDOR techniques
```

```text
$hkone research GraphQL authorization bypasses
```

```text
$hkone extract SSRF patterns from recent disclosed reports and turn them into a checklist
```

## License

MIT
