---
name: hkone
description: Extract techniques, exploitation patterns, and bug bounty methodologies from disclosed HackerOne Hacktivity reports using adaptive search URLs. Use when researching recent vulnerability techniques, looking up HackerOne report references, or turning Hacktivity reports into playbooks or skills.
---

# hkone — Adaptive HackerOne Hacktivity Research

Use this skill to search for and extract techniques from disclosed reports on HackerOne Hacktivity dynamically, tailored to the topic, CWE, or target being analyzed.

## 1. Adaptive URL & Search Construction

Use the following base template:

```text
https://hackerone.com/hacktivity/overview?queryString=<QUERY>&sortField=<SORT>&sortDirection=DESC&pageIndex=<PAGE>
```

Adjust the parameters dynamically based on the user's request:
- **`<QUERY>`** (URL-encoded):
  - Default: `disclosed%3Atrue`
  - Add topic/vulnerability: `disclosed%3Atrue%20AND%20<keyword>` (e.g., `ssrf`, `idor`, `graphql`, `oauth`, `race condition`, `xss`)
  - Add specific program: `disclosed%3Atrue%20AND%20team%3A<handle>`
  - Add CWE: `disclosed%3Atrue%20AND%20cwe%3A<CWE-ID>`
- **`<SORT>`**:
  - Most recent: `latest_disclosable_activity_at` (default)
  - Most popular / highest impact: `popular` or `total_awarded_amount`
- **`<PAGE>`**:
  - Start at `0`, increment (`1`, `2`, etc.) if more report samples are needed.

**Search Fallback:** Because Hacktivity overview pages are JS/GraphQL-rendered, if direct fetching does not return report details, fall back to web search with `site:hackerone.com/reports <keyword> disclosed`.

## 2. Technique Extraction (Do Not Copy Verbatim)

For each relevant report found, extract only the core technical details:
1. **Vulnerability Class & Root Cause:** What architectural or logic flaw caused the issue.
2. **Target Preconditions:** Characteristics of the vulnerable endpoint, parameter, or feature.
3. **Core Steps / Payload:** The request pattern, bypass, or execution sequence that succeeded.
4. **Verification:** How to prove valid impact without causing damage.

## 3. Boundaries

- Use strictly for defensive research, authorized testing, and educational playbooks.
- Never copy raw report text verbatim; distill into reusable technical patterns.
- Never execute payloads against live targets without explicit authorization.

## 4. Output

- If the user asks for **research/summary**: present findings using this structure:
  ```markdown
  ### <Technique Name>
  - **Root Cause:** ...
  - **Preconditions:** ...
  - **Core Steps / Payload:** ...
  - **Reference:** <HackerOne Report URL>
  ```
- If the user asks to **turn it into a new skill/playbook**: distill recurring patterns across multiple reports into a concise `SKILL.md` in your project's skills directory (e.g., `.opencode/skills/<skill-name>/SKILL.md` or `.agents/skills/<skill-name>/SKILL.md`).
