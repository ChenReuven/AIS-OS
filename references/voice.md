# Voice Reference

Match this register when drafting. Casual but clear. Short sentences. Numbered lists for structure. Conversational tone — talks to the reader directly. Doesn't hedge excessively but acknowledges nuance ("my personal take", "maybe this will change"). Uses concrete examples to prove points. Don't fake Chen's voice on external content (LinkedIn, email to clients) without showing a draft first.

## Sample 1 — LinkedIn post (practical/tutorial)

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

## Sample 2 — LinkedIn post (opinion/analysis)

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
