# AIS-OS Intake

This is the source-of-truth file for your AIOS. Fill it in by typing, voice-pasting (Wispr Flow / OS dictation), or running `/onboard` for a guided conversation. Whichever mode, this file is what `/onboard` reads to scaffold your Day-1 setup.

**Hard cap: 7 questions.** Each answerable in under 60 seconds. Don't overthink — you can edit and re-run `/onboard` any time.

---

## Q1 — Who are you, what do you sell, who do you sell it to?

Identity, offer, ICP. One paragraph each is fine.

```
Chen Reuven | 40 | Staff Software Engineer @ Palo Alto Networks.
I build lean SaaS products — small, niche tools that generate stable MRR. Not chasing unicorns. Building cash engines.

Current portfolio:
- SafeDeal — maintenance mode, generating ~$1K/month passive
- Sketch Screen — anchor project. Drawing/annotation tool for screen sharing. Launched, 80+ waitlist, freemium + $10/mo premium. First paying users confirmed.
- Parallel exploration: AliSnap, Deallist, Kodami, and new ideas worth testing.

ICP: depends on the product. Sketch Screen targets remote teams and presenters who need real-time visual collaboration during calls.

North star: gradual financial independence through SaaS assets. ₪20K MRR side income → ₪45K decision point → ₪90K full freedom.
```

---

## Q2 — Paste 1-2 things you've written recently. Don't edit them.

An email, a LinkedIn post, a DM, a doc — anything that sounds like you when you're not trying. **Paste verbatim.** Do not type these mid-conversation with Claude — chat-shaped samples are worse than no samples (voice contamination).

```
Ever feel like you have no idea what your agent is actually capable of?

For example, maybe you want to know what capabilities Claude Code, Codex, or any other tool has inside your current repo.

Or maybe you want to understand what tools are available to ChatGPT, Claude, or any other coding agent.

Run this prompt:

"List all core, built-in non-MCP development tools available to you. Display in bullet format. Use Python function syntax with parameters."

You'll get a clear list of exactly which tools and capabilities the agent has in the specific directory or environment you're currently working in.

Example:

* Read — Read a file from the filesystem
* Edit — Make exact string replacements in a file
* Write — Write or overwrite a file
* Bash — Execute a shell command
* Agent — Spawn a subagent for complex or parallel tasks
* Workflow — Run a deterministic multi-agent orchestration script
* Skill — Execute a named skill or slash command
* AskUserQuestion — Ask the user a clarifying question
* ToolSearch — Fetch schemas for deferred tools by name or keyword
```

```
Are AI Loops the future?

My personal opinion, at least as of today: no.

This is just my personal take, and maybe a slightly unpopular one.

Boris from Claude Code and Peter from OpenAI have both been pointing in that direction in their tweets, but they don't face the same constraints that most other people do.

Maybe this will change in the future, but right now I'm not convinced this is the right direction for most production systems.

A few reasons:

1. Token cost
   Every loop is another model call, then another, and another. Very quickly, you can find yourself spending tens or hundreds of thousands of tokens on a task that could possibly have been solved in just a few focused steps.

2. Inconsistent results
   Quite often, the agent simply "spins in circles." It tries one approach, changes direction, goes back, and keeps burning tokens without getting meaningfully closer to a better solution.

3. Response time
   Users like fast responses. When an agent performs 10, 20, or 30 iterations, the waiting time becomes very noticeable.

4. Complexity
   It's easy to add another loop. It's much harder to know when to stop, how to measure progress, and how to prevent the system from doing unnecessary work.

5. Most problems don't require it
   In practice, in many cases, a well-defined workflow, good tools, and high-quality context produce better results than simply letting the model "think more and more."

I do think loops have a place in research tasks, complex planning, deep debugging, or very open-ended work.

But right now, it feels like the industry sometimes uses loops as a way to compensate for systems that were not designed well enough.

Sometimes, 3 smart steps are better than 30 autonomous ones.

What do you think? :-)
```

---

## Q3 — What are your 2-3 biggest priorities for the next 90 days?

Quarterly priorities. Not yearly aspirations. Things that, if not done by July, would make you say "I wasted Q2."

```
1. Automoto ecommerce — generate $100/month revenue by end of September
2. Telegram price-drop bot (AliExpress, eBay, Best Buy etc.) — MVP live, $10 revenue in first month
3. New AI leader role at Palo Alto — understand the roadmap, learn AI SDLC and AI Harness, establish credibility
```

---

## Q4 — Where does revenue actually land, and where is it tracked?

Multiple answers OK. Stripe? Skool? GoHighLevel? QuickBooks? A spreadsheet?

```
SafeDeal — direct bank transfer
Automoto — direct bank transfer
Sketch Screen — Lemon Squeezy
No centralized tracking mentioned.
```

---

## Q5 — Where do you talk to customers, your team, and the outside world day-to-day?

Email (which one — Gmail / Outlook)? Slack? Teams? DMs (Skool / Discord / iMessage)? Phone?

```
Gmail, LinkedIn, Twitter/X, Facebook, WhatsApp
```

---

## Q6 — Where do meeting recordings, notes, and important docs live?

Granola? Otter? Fireflies? Google Drive? Notion? Dropbox? A folder on your desktop you keep meaning to organize?

```
Google Drive for docs/files, Todoist for tasks, Trello for project boards. No meeting recorder mentioned.
```

---

## Q7 — What's the one task that eats your week, and where do you currently track work?

The single biggest time-suck or recurring drudgery. Plus where tasks/projects live (ClickUp / Asana / Linear / Notion / a notebook).

```
Top time-sinks: writing marketing content and writing software for side projects.
Work tracked in: Todoist + Trello.
Limited evening hours (after full-time job + kids) — every minute counts.
```

---

When this file is filled, run `/onboard` (or re-run it) and the wizard will scaffold your Day-1 file set: `context/`, `references/voice.md`, populated `connections.md`, and a filled `CLAUDE.md`.
