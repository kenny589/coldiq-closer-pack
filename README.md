# The CLOSER Pack 🤝

**5 Claude agents that handle the 30–45 minutes of work after every discovery call — so you walk into the next meeting already prepared.**

Built by [ColdIQ](https://coldiq.com). Used on real deals. Given away free.

---

## The problem

Prospecting AI gets all the attention. The work that actually *closes* the deal is still mostly manual.

For us, every discovery call was followed by 30–45 minutes of:

- Pulling out what they said about their pain
- Scoring whether they're someone we can actually sell to
- Replaying how the call went
- Drafting a follow-up that won't get ignored
- Mapping a campaign idea to pitch them next

So we built 5 agents that do all of it. Paste in the transcript and the prospect's domain, and the pack runs.

**~30 minutes back on every prospect.**

---

## The 5 agents

| # | Agent | What it does | Needs |
|---|-------|--------------|-------|
| 1 | [**SPICED Call Analyzer**](prompts/1-spiced-call-analyzer.md) | Extracts the deal into Situation / Pain / Impact / Critical event / Decision + flags every gap | Transcript |
| 2 | [**ICP Fit Scorer**](prompts/2-icp-fit-scorer.md) | Scores the prospect 0–100 against your ICP with hard gates — keep / nurture / pass | Domain (+ transcript) |
| 3 | [**Personalized Follow-Up Writer**](prompts/3-personalized-follow-up-writer.md) | Writes the follow-up email in *their* words, not a template | Transcript |
| 4 | [**GTM Campaign Ideator**](prompts/4-gtm-campaign-ideator.md) | Designs a tailored outbound campaign to pitch them next, from a catalog of proven plays | Domain (+ transcript) |
| 5 | [**Account Brief Generator**](prompts/5-account-brief-generator.md) | One-page pre-meeting brief: who's in the room, what they care about, your game plan | Everything above |

Each agent is a single prompt. Open the file, copy the prompt, paste it into Claude, drop in your transcript and domain.

---

## Quick start (60 seconds)

1. Open [`prompts/1-spiced-call-analyzer.md`](prompts/1-spiced-call-analyzer.md).
2. Copy everything inside the ` ``` ` code block.
3. Paste it into [Claude](https://claude.ai).
4. Replace `{{TRANSCRIPT}}` with your call transcript. Send.
5. Repeat for the other four (or run them all at once — see below).

**Want all five in one shot?** Use [`run-the-full-pack.md`](run-the-full-pack.md) — one prompt that runs the entire sequence from a transcript + domain.

**One thing to customize:** Agent 2 (ICP Fit Scorer) has a `YOUR ICP` block. Edit it once with your sectors, deal size, and deal-killers — then it's yours forever. Everything else works out of the box.

---

## How to get the most out of it

- **Best setup:** create a [Claude Project](https://support.anthropic.com/en/articles/9517075-what-are-projects) for each agent and paste the prompt as the custom instructions. Then you just drop in a transcript each time — no re-pasting.
- **Even faster:** turn each one into a [Claude Code](https://claude.com/claude-code) slash command or subagent. (We run ours as live microservices — these prompts are the distilled brains of them.)
- **Run order:** 1 → 2 → 3 → 4 → 5. Agent 5 is the capstone — feed it the outputs of 1, 2, and 4 for the sharpest brief.

See [`SETUP.md`](SETUP.md) for the Projects / Claude Code setups.

---

## What's inside

```
closer-pack/
├── README.md                  ← you are here
├── SETUP.md                   ← Claude Projects + Claude Code setup notes
├── run-the-full-pack.md       ← run all 5 agents in one prompt
└── prompts/
    ├── 1-spiced-call-analyzer.md
    ├── 2-icp-fit-scorer.md
    ├── 3-personalized-follow-up-writer.md
    ├── 4-gtm-campaign-ideator.md
    └── 5-account-brief-generator.md
```

---

## Who made this

These are the distilled versions of agents we run in production at **ColdIQ** — a GTM agency that builds and runs outbound systems for B2B companies. The frameworks inside (the 100-point scoring model, the Crawford-style copy rules, the 19-play outbound catalog) are the same ones behind the systems we've used to help take ColdIQ to $7M ARR.

If you want the done-for-you version — the live systems, not the prompts — that's what we do. → [coldiq.com](https://coldiq.com)

---

## License

[MIT](LICENSE). Use it, fork it, ship it. A ⭐ or a tag back is appreciated but not required.

*Built with [Claude](https://claude.ai).*
