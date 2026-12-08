# Floating Agent

A floating AI agent that lives on your screen, talks like a friendly and honest assistant (voice and text, any language), and completes tasks for you: social media, lead finding, business growth, and more.

> **Status: early stage (idea + spec).** Nothing here is production-ready yet. See [SPEC.md](SPEC.md) for the full plan.

## The Golden Rule: Approval First

The agent never acts on its own. Before every action (publish, send, upload, save, delete, spend, contact anyone) it shows an approval card:

> "I want to do: [action]. Preview: [details]. **Approve** / **Edit** / **Reject**"

Nothing runs until you press Approve. This is enforced in code by one central approval gate, not left to the AI model's judgment.

## Planned Features

- **Task agent:** give a goal, the agent plans and works step by step, showing its work.
- **Skills:** small reusable abilities (draft a post, find leads, update a sheet). New skills can be added over time.
- **Providers:** switchable AI models (Gemini first, then others).
- **Connectors:** Instagram/Facebook, LinkedIn, X, Gmail, Google Sheets/Drive. Official APIs first.
- **Automation mode:** n8n/Zapier-style workflows (trigger + chain of skills, with approval steps).
- **Voice and text:** push-to-talk, multilingual.
- **Business assistant:** tell it about your business and goals; it breaks them into tasks.
- **Platforms:** Windows floating app first, then phone remote control.

## MVP (Version 1)

- Text chat with the approval card system
- Skill 1: social media post draft (draft only)
- Skill 2: lead finding (research and Google Sheet only, no messages sent)

## Architecture

One shared **brain** (agent logic, planner, skills, providers, connectors, memory, scheduler, approval gate) with multiple clients (web prototype, Windows app, phone).

```
floating-agent/
├── SPEC.md          # full project spec
├── README.md
├── .env.example     # names of required keys (no real values)
└── (code coming soon)
```

## Getting Started

Setup instructions will be added once the first prototype is committed.

## Safety and Privacy

- API keys live only in `.env` or secret storage. **Never commit keys.** `.env` is in `.gitignore`.
- Every action is logged and requires approval.
- Microphone is off by default (push-to-talk). Clear indicator when listening or viewing the screen.
- No bulk spam outreach and no scraping that breaks platform terms.

## Contributing

Ideas and improvements are welcome once the project is open to contributors.

1. Open an issue or discussion with your idea.
2. For code: fork, create a branch, and open a pull request.
3. All changes are reviewed by the maintainer before merging.
4. Never include API keys, personal data, or business data in a pull request.

## License

To be decided (for example MIT or Apache 2.0). Add a `LICENSE` file before making the repo public.
