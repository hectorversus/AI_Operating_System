# Start here — installing your AIOS

Welcome. This folder is your **AI Operating System (AIOS)** — a setup that turns Claude Code into a thought partner that knows your business, your priorities, and how you write.

It ships empty on purpose. You'll fill it with a 15-minute guided interview. Here's how to get going.

---

## What you need first

1. **A Claude account** (Pro or Max works best for daily use).
2. **Claude Code** installed on your computer.

### Installing Claude Code

The easiest path, especially if you're not technical:

- **Claude Code desktop app (recommended)** — download it for Mac or Windows from the official page: https://claude.com/claude-code . Install it like any normal app, sign in with your Claude account.
- **Command line (optional, for the technical)** — if you live in a terminal, you can install via `npm install -g @anthropic-ai/claude-code`, then run `claude`. Full instructions: https://docs.claude.com/claude-code .

If in doubt, use the desktop app.

---

## The 4 steps

### 1. Put this folder somewhere you'll find it
Keep the whole folder together — for example in your Documents. Don't split the files up; they work as a set. (Feel free to rename the folder to something like `My-AIOS`.)

### 2. Open the folder in Claude Code
- **Desktop app:** open Claude Code and point it at this folder (Open project / Open folder).
- **Command line:** open a terminal in this folder and run `claude`.

When it opens, Claude Code automatically reads the `CLAUDE.md` file here — that's your AIOS's operating manual.

### 3. Run the onboarding
In the chat, type:

```
/onboard
```

It runs a **7-question interview** (about 15 minutes). Answer honestly — short answers are fine. At the end it writes your personalized setup automatically: who you are, your priorities, your voice, and your tools.

### 4. Try the magic prompt
Once onboarding finishes, ask:

```
what should I focus on this week?
```

If the setup worked, it answers in your voice and ties back to the priorities you just gave it. That's the moment it clicks.

---

## The one rule

When onboarding asks for **writing samples** (Question 2), **paste real text** — a recent email or post. Don't type something fresh on the spot. Samples written in the chat get shaped by the conversation and your AIOS will sound generic instead of like you.

---

## Your weekly rhythm

- **Day 1 (today):** run `/onboard`. Then use it — bring it real questions.
- **Day 7:** run `/audit`. It scores how complete your setup is and shows the top gaps to close.
- **Day 14, then weekly:** run `/level-up`. It finds one task worth automating and helps you ship it. One per week.

---

## What's in this folder

| Item | What it's for |
|---|---|
| `CLAUDE.md` | Your AIOS's operating manual. Filled in by `/onboard`. |
| `aios-intake.md` | The 7 questions. You can edit this and re-run `/onboard` any time. |
| `context/` | What your AIOS knows about you and your business. |
| `references/` | Frameworks and, later, your voice samples and guides. |
| `connections.md` | The list of tools your AIOS can reach. |
| `decisions/log.md` | A running record of decisions you make. |
| `EXPANSIONS.md` | What to add to your AIOS as you grow. |

---

## Stuck?

Message me — Hector — and I'll walk you through it. That's part of the setup.
