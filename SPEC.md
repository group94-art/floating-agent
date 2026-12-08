# Floating AI Agent: Project Spec

## 1. Vision
A floating AI agent that lives on the user's screen, talks like a friendly real friend (voice and text, any language), and completes tasks on the user's behalf. Example: "Handle my social media" -> the agent drafts posts, edits them, and (after approval) publishes them. It can also act as a business assistant: "This is my business, find me leads and help me grow it."

## 2. Golden Rule: Approval First
The agent must NEVER perform any action on its own. Before every action (publish, send, upload, save, delete, spend money, contact anyone) it shows an approval card:

> "I want to do: [action]. Details: [preview]. [Approve] [Edit] [Reject]"

Nothing happens until the user taps Approve. This applies to every skill and every connector. It is enforced in code by one central approval gate, not left to the model's judgment.

## 3. Core Features
- **Task agent:** user gives a goal; agent makes a plan and executes step by step, showing work to the user.
- **Skills:** small reusable abilities (write post, make image, find leads, update sheet). New skills can be added over time, and the agent can propose new skills (user approves before they are installed).
- **Providers:** switchable AI models (Gemini first; later Claude, OpenAI, image/video models).
- **Connectors:** Meta (Instagram/Facebook), LinkedIn, X, Gmail, Google Drive/Sheets, etc. API connectors first; screen control only when no API exists.
- **Automation mode (n8n/Zapier style):** workflows = trigger + chain of skills, with approval steps. Triggers: schedule, new email, new order, manual button.
- **Voice + text:** speech-to-text, text-to-speech, push-to-talk first. Understands many languages (speaking quality depends on language).
- **Friend personality:** short, warm replies, remembers the user's projects, honest (flags risks and mistakes, not only "yes").
- **Business assistant mode:** stores a business profile (what, for whom, where, budget, goals), turns goals into tasks with numbers and deadlines (e.g. "20 qualified buyers in 30 days").
- **Memory:** business profile, preferences, past decisions.

## 4. Platforms
1. Windows desktop app: floating overlay (main client).
2. Phone app: remote control first (send tasks, approve actions; work runs on PC).
3. Android full control: later.
4. iOS: remote/chat only (Apple does not allow controlling other apps).

## 5. Architecture
One shared **brain (backend)** + multiple clients.
- Brain: agent logic, planner, skills registry, providers, connectors, memory, scheduler, approval gate.
- Clients: Windows app (Electron), phone app, web prototype.
- Workflows stored as JSON/YAML.

## 6. Safety and Privacy
- Private GitHub repository.
- API keys only in `.env` or secret storage. Never in code or repo.
- Approval gate on every action; action log the user can review.
- Always-listening mic is OFF by default (push-to-talk); clear indicator when listening or viewing the screen.
- No bulk spam outreach and no scraping that breaks platform terms. Use official APIs and public sources.

## 7. MVP (Version 1)
- Text + voice chat (Windows first).
- Approval card system.
- Skill 1: social media post draft (draft only, no upload).
- Skill 2: lead finding (research + Google Sheet only, no messages sent).
- Everything else comes later as new skills.

## 8. Build Roadmap
1. Private GitHub repo (done).
2. This SPEC.md in the repo.
3. Prototype in Google AI Studio: text chat + Gemini brain + approval card.
4. Save prototype to GitHub.
5. Skill system with approval gate.
6. Skill 1: post draft. Skill 2: lead finding.
7. Connectors for publishing/outreach (with approval).
8. Electron floating window.
9. Voice.
10. Automation scheduler.
11. Phone remote control.

## 9. Prompt for Google AI Studio (Step 3)
Build a web app prototype called "Floating Agent".
- A clean chat UI (text input, message list) powered by the Gemini API. Read the API key from an environment variable, never hardcode it.
- The assistant speaks like a friendly, honest friend, replies briefly, and understands any language the user writes in.
- Add an **Approval Gate**: whenever the assistant wants to take an action (not just answer), it must return a structured action object (type, title, details/preview). The UI shows it as an approval card with Approve / Edit / Reject buttons. Nothing is executed until Approve is pressed. Log every approved or rejected action in a visible history panel.
- Add a skills folder structure with one example skill, `draft_social_post`, which only produces a draft and requires approval before any "publish" action (publishing can be a mock for now).
- Keep the code modular (separate files for chat, skills, approval gate, provider) so providers and skills can be added later.
- Do not build anything else yet.
