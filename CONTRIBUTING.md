# Contributing to Floating Agent

Thanks for wanting to help! Ideas, skills, connectors and bug fixes are all welcome.

## Ways to contribute
- **Ideas:** open an issue using the "Idea" template.
- **Skills:** add a new skill (see `docs/SKILLS.md`).
- **Connectors:** add a new platform connector (see `docs/CONNECTORS.md`).
- **Bugs and docs:** fixes and improvements are always welcome.

## Workflow
1. Fork the repo and create a branch: `feature/short-name`.
2. Make your change. Keep it small and focused.
3. Test it. Confirm the approval gate still blocks every action until approved.
4. Open a pull request using the template.
5. The maintainer reviews. All merges to `main` require review.

## Non-negotiable rules
1. **Approval first.** Any code that performs an action (publish, send, upload, delete, spend, contact someone) MUST go through the approval gate (`docs/APPROVAL_GATE.md`). PRs that bypass it will be rejected.
2. **No secrets.** Never commit API keys, tokens, passwords, personal data or business data. Use `.env` and update `.env.example` with key names only.
3. **Respect platform rules.** No spam automation, no scraping that violates a platform's terms.
4. **No hidden behavior.** No telemetry, no network calls to unlisted servers, no obfuscated code.

## Code style
- Clear names, small functions, comments for non-obvious logic.
- One skill = one folder. One connector = one file.
- Update docs when you change behavior.
