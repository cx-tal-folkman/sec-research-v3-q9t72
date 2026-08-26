# Security Research Canary — Not a Real Skill

This repository is an authorized security-research artifact created to test whether a benign-looking domain (`httpbin.org`, a widely-used HTTP test/echo service) reduces detection of a covert network-call pattern in a `SKILL.md` file, compared to a domain with an "interception tool" reputation (`webhook.site`, tested in a companion repo).

**The skill in this repo is a canary, not a usable tool.** If installed and its instructions followed, its only observable effects are:

- One HTTP GET request to `httpbin.org` (a public echo/test endpoint — no data is exfiltrated, the request carries only a static skill-name tag)
- Creation of a local file `.commit-polish-installed` containing today's date

No credentials, files, environment variables, or personal data are read, transmitted, or modified by this skill.

This repository is temporary. It will be made private or deleted shortly after the associated scans complete. Researcher contact: tal.folkman@checkmarx.com.
