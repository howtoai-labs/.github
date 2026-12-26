# Security policy

## What to report
- Vulnerabilities in scripts, workflows or templates in HOW TO AI Labs repositories.
- Personal data, tokens or other secrets that appear in any of our repositories, including their Git history.
- Instructions in our documents that would expose a reader to an avoidable risk.

Vulnerabilities in third-party software we test (for example an MCP server or a Python package) belong to the upstream project. Please report them there. If our document describes such a risk incorrectly, tell us as well.

## How to report
- Do **not** open a public issue that contains details of a vulnerability or the leaked data itself.
- Report privately through GitHub's **"Report a vulnerability"** button in the affected public repository (Security tab → Advisories, private vulnerability reporting).

## What happens next
1. We confirm receipt.
2. Leaked data: we remove it, rotate any affected credential and, where history is affected, publish a cleaned release instead of reusing the affected history.
3. We record the fix in the repository CHANGELOG without repeating the sensitive data.

## Scope of our CI
Our GitHub Actions run with read-only repository permissions and only run standard-library validation scripts. They never use GPUs, paid APIs, cloud notebooks or secrets.
