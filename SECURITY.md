# Security Policy

This project can act on accounts (social media, email, sheets). Security matters.

## Reporting a vulnerability
Please do **not** open a public issue for security problems. Contact the maintainer privately (GitHub profile contact or private security advisory: Security tab -> "Report a vulnerability").

Include what you found, how to reproduce it and the possible impact.

## Security principles
- Approval gate on every action; it cannot be disabled by a skill or by the AI model.
- Secrets only in `.env` or a secret manager. Never in code, logs, prompts or the action history.
- Connectors request the minimum permissions (scopes) needed.
- Skills run with only the connectors they declare.
- Third-party skills must be reviewed before installing; the agent asks approval before installing any skill.
- Action log records what was approved or rejected, without storing secrets.

## If a key leaks
1. Revoke or rotate the key immediately at the provider.
2. Remove it from the repo and rewrite git history if needed.
3. Check the provider's usage logs for misuse.
