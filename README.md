# kata-skills

Varun Mayya's [Kata](https://kata.ai) frameworks, converted into Claude `Skills.md` files you can drop into any Claude Project or local skills folder.

---

## What is this?

Kata is a structured way to transfer expert mental models into reusable knowledge. This repo takes those frameworks and converts them into Claude-compatible `SKILL.md` files — so you get the full reasoning pattern of each Kata, wired directly into Claude's context.

Drop a `.md` file into your skills folder, and Claude operates with that expert's framework baked in. No re-explaining. No pasting context. It just works.

---

## Skills included

| File | What it does |
|------|-------------|
| `Writer-kata-skills.md` | Human-voice writing across LinkedIn, X, blogs, and YouTube scripts. Clear structure rules, hook patterns, banned phrases, and a quality bar that cuts AI slop at the root. |
| `Marketing-kata-skills.md` | First-principles marketing — attribution models, ROAS traps, brand vs. performance tradeoffs, and channel diagnosis. Built for founders and growth operators. |
| `leadership-kata-skills.md` | Leadership frameworks covering team decisions, culture-building, and operating as a manager. Practical, not theoretical. |
| `scaling-startup-kata-skills.md` | Startup scaling playbook — hiring, ops structure, growth stages, and the decisions that break companies between $1M and $10M ARR. |

---

## How to use

### Option 1 — Claude Projects (recommended)

1. Open a Claude Project
2. Go to **Project knowledge** → **Add content**
3. Paste or upload the relevant `.md` file
4. Claude will use the framework automatically in every conversation in that project

### Option 2 — Local skills folder (Claude Desktop / Claude Code)

```bash
# Clone the repo
git clone https://github.com/MonishGosar/kata-skills.git

# Copy the skill you want into your skills directory
cp kata-skills/Writer-kata-skills.md /path/to/your/skills/writer/SKILL.md
```

Then reference it in your system prompt or project context.

### Option 3 — Paste directly into context

If you're using the API or a one-off conversation, paste the contents of any `.md` file at the start of your system prompt. Works immediately.

---

## Why Skills.md format?

Claude reads and applies `SKILL.md` files as persistent behavioral instructions — not just reference docs. The format tells Claude *how to think*, not just *what to know*. That means you get consistent output quality without prompting for it every time.

The difference between pasting a plain framework and using a properly structured `SKILL.md` is the difference between giving Claude a textbook and giving it an expert sitting at the keyboard.

---

## Credits

All Kata frameworks were originally created by **Varun Mayya** at [kata.ai](https://kata.ai).

This repo converts them into Claude-compatible format for personal and professional use. If you find value in these frameworks, go check out Varun's original work.

---

## Contributing

Have another Kata you've converted? PRs welcome.

File naming convention: `{topic}-kata-skills.md`

---

## License

Personal use. Credit Varun Mayya for the original frameworks. See `README.md` for attribution details.
