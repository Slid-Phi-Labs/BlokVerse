# Security

Report vulnerabilities privately to corey@slidphilabs.com. Do not open a
public issue for a suspected vulnerability, and never include secrets,
keys, tokens, or personal data in a report.

Scope notes:
- This repo touches on-chain game/custody code; reports about key handling,
  custody, or prize/vault logic are highest priority.
- Secrets live only in the owner-only local vault - never in this repo,
  issues, or chat. Names and locations of secrets may be referenced;
  values must not be.
- Fail-closed is the house rule: when a check cannot run, the expected
  behavior is refusal with a plain-words reason, not a guessed pass.
