# Setup Notes

Three ways to run the CLOSER pack, from zero-setup to power-user.

---

## Option 1 — Just paste it (0 minutes)

1. Open any prompt in [`prompts/`](prompts/).
2. Copy everything inside the ` ``` ` code block.
3. Paste into [claude.ai](https://claude.ai).
4. Replace the `{{PLACEHOLDERS}}` (like `{{TRANSCRIPT}}` and `{{DOMAIN}}`) with your real inputs.
5. Send.

Good for trying it out. The downside: you re-paste the prompt every time.

---

## Option 2 — Claude Projects (recommended)

Make each agent reusable so you only ever paste a transcript.

1. In [claude.ai](https://claude.ai), create a new **Project** for each agent (e.g. "SPICED Analyzer", "ICP Scorer", …).
2. Open the agent's `.md` file, copy the prompt from the code block.
3. Paste it into the Project's **custom instructions**, but **delete the `{{PLACEHOLDER}}` lines at the bottom** — you'll provide those in chat instead.
4. Now, to use it: open the Project and just paste your transcript / domain as a normal message.

One-time setup, then it's two clicks forever. This is how most people should run it.

> **Customize Agent 2 once:** the ICP Fit Scorer has a `YOUR ICP` block. Edit it with your own sectors, deal size, and deal-killers before saving it to a Project. The other four work as-is.

---

## Option 3 — Claude Code (power users)

If you live in the terminal, turn these into slash commands or subagents.

**As slash commands:** drop each prompt into `~/.claude/commands/` as a `.md` file (e.g. `spiced.md`), then run `/spiced` and paste your transcript. ([Docs](https://docs.claude.com/en/docs/claude-code/slash-commands))

**As subagents:** define each as a subagent in `.claude/agents/` so you can chain them — e.g. have the SPICED output feed straight into the Account Brief. ([Docs](https://docs.claude.com/en/docs/claude-code/sub-agents))

This is closest to how we run them at ColdIQ — except ours are live microservices wired to Fireflies, Clay, and our CRM. These prompts are the distilled brains of those services.

---

## Getting good transcripts

Any of these work — the agents handle messy auto-transcription fine:

- **Fireflies / Otter / Fathom / tl;dv** — export the transcript as text
- **Zoom / Google Meet** — turn on transcription, copy the result
- **Granola / a manual recap** — even rough notes work, the output just gets sharper with more detail

Paste the whole thing. Speaker labels help but aren't required.

---

## Tips

- **Run order:** 1 → 2 → 3 → 4 → 5. Agent 5 (Account Brief) is the capstone — feed it the outputs of 1, 2, and 4 for the best result.
- **Thin transcript?** The agents will flag what's missing instead of inventing it. That's a feature — the gaps tell you what to ask next time.
- **Make it yours:** these are starting points. Tighten the rules, swap in your own copy voice, add your real deal-killers. The more specific to your business, the better the output.
