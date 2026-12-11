### metadata
title: How I Used AI in 2026
subtitle: A year of experiments in AI-assisted software engineering
card_label: Retrospective
force_gradient: blog-card-grad-1

seo_description: A retrospective on AI-assisted software development in 2026, covering workflow orchestration, context engineering, developer tooling, and model selection.
embed_text: How my approach to AI-assisted software development evolved throughout 2026, what tools I built along the way, and what I learned from using them.

is_published: true
is_featured: true

tags: ["AI", "Engineering", "Developer Tooling"]
topic: null

thumbnail: null

created_at: 2026-12-04T11:45:37+01:00
modified_at: null
### metadata

<img src="/static/blog_media/our-engineering-vs-their-vibecoding.jpg" alt="The state of engineering discourse in 2026">

## I became a manager of myself

Back in January 2026, most of the code I produced was written by me.
I did use AI tools extensively, but that was limited to brainstorming (ChatGPT) and autocomplete (GitHub Copilot). I still typed out the majority of my output myself.

By December of the same year, it had been months since I'd written anything more than a few lines at a time, and I barely remember what a deep coding session feels like.

To be honest, I'm still not sure how I feel about that, or if that will have a larger effect on my ability to understand generated output, but I guess it's somewhat similar to the classic developer-turned-manager path of losing touch with minute details and focusing on the bigger picture instead.

This did however coincide with me making my way into architecture and software design, so I can probably consider myself lucky for getting a taste of designing and managing without having actual people mad at my mistakes. It also made for some quite unique and interesting experiences and workflows that I would have considered unusual and unorthodox before.

## Opus & Sonnet - Is more better?

I'm going to open up with something opinionated and slightly controversial (at least to AI-happy circles) and state that I prefer using Sonnet over Opus for 99% of my work, and have done so for quite some time now (probably since Opus 4.8 released).

By mid-2026 I've stopped observing frontier LLMs making obvious mistakes.
In an environment with strong deterministic tools (linters, static analysis, unit tests...) I've found that the issue is more often than not in unclear specs and underspecified requirements rather than the model failing to write proper syntax or hallucinating libraries and functions that do not exist.

Further, I make it my mission to never leave space for the AI to make a decision - if I'm forced to own output which I didn't create, the least I can do is control the direction. Essentially, the model can't read my mind anyway so I'd rather go with a faster model that allows me to iterate quicker than a heavier and more expensive model wasting tokens on output I will throw away.

In short, I recommend giving "weaker" models a try - using a top-of-the-line frontier model such as Fable to change a button color should **not** be the way to go.
In fact, lately I've started considering even Sonnet slightly overkill (unless in an orchestration role), which is why I also recommend experimenting with open weight coding models. Mixture-of-experts models, such as Qwen's 27B and 35B models, are a great start for local hardware (if you have the RAM for it).

## Context engineering

As I've mentioned in the previous section, most frontier models tend to do what I tell them to do.
That's exactly where problems surface - thoughts and human language aren't logical and unambiguous like the code is; how you say something is almost as important as what you say, and how what you say fits into the bigger picture is often even more important.

In the subsections below I will roughly outline the evolution of how I interacted with AI tools.
If you haven't already, I recommend experimenting with them yourself and finding a workflow that suits you.

#### Plan mode

You've finally decided to try out your Claude subscription. You open up the chat window, type in "do stuff, make no mistakes", click enter and then come back to a 50-file diff with hundreds or thousands of line changes. But it isn't quite what you wanted - despite using the latest and greatest, Claude completely missed the point of what you instructed it to do.

The first step everyone takes after that is trying out the plan mode. It's a simple concept: you make the AI show you whether you two are on the same page, and if you aren't it's much faster to spot and fix than trying to review a finished implementation.

You can also run multiple plan mode instances at once without the risk of stuff breaking because of code changes and context shifts.

#### Splitting the workflow into phases

Plan mode is great up until the point you hit a context wall and start to feel frustrated. Spotting and fixing the issues in the plan turns into a back-and-forth shouting match, and your prompts into a stream of verbal abuse that would've been grounds for an extended HR session had it been a living person instead of a computer algorithm on the other end of that chat.

It's a context issue - your one session holds all the history and memory from initial brainstorming to exploring the codebase, and the model can no longer reliably tell apart the latest direction and decision from what you decided is not practical 20 messages ago.

This is the point where you'll learn about artifacts (also known as handover documents). The idea is to dump any conclusions, decisions, details of the explored code, warnings, notes, gotchas and other output of a session into a plain text file that can then be used by follow-up sessions without having to re-explore and re-decide everything, and more importantly, the model is no longer confused about what's decided and what isn't.

If you want to check out something more concrete, I went a step further and designed [something I call *Maestro*](https://github.com/knork-fork/maestro). Instead of free-form prompting, it forces every ticket into a set workflow with defined phases, and also applies conventions (user-defined business and code rules). The idea is to start a ticket's next phase in a new session so context always starts fresh, while decisions and information are carried over via artifacts.

#### How I set up my projects

By this point it should be clear that you can't just dump whole project context into a single `CLAUDE.md` file and call it a day. Project's `CLAUDE.md` (or `AGENTS.md`) file should be a guide on how to explore and use the project, rather than list every single rule, decision and feature description.

Recently I've been experimenting with self-updating `CLAUDE.md` files. The catch-22 was that either the `CLAUDE.md` was left outdated and too terse to help new sessions, or it would get auto-updated every time the harness did something which led to the `CLAUDE.md` getting overfilled with garbage that muddied the context and did more harm than good.

After a lot of trial and error I've finally reached a happy medium, so as a treat for you reading this far I'm including it below:

| File    | Description |
| ---------- | --------- |
| <a href="/static/blog_media/how-i-used-ai-claude-md.txt" target="_blank" rel="noopener">claude-md</a>    | Initial project-root `CLAUDE.md` with self-update instruction      |
| <a href="/static/blog_media/how-i-used-ai-subproject-skill.txt" target="_blank" rel="noopener">claude-md-subproject</a>      | Skill for creating a `CLAUDE.md` for a specific feature, subproject or module that needs to split off from the main `CLAUDE.md` to prevent overflowing the context       |

## To read or not to read

As I've mentioned above, I rarely leave space for the AI to make a decision, and the same goes for trusting its output - I don't. I dislike the position of being responsible or owning something and then just handing it over to the next person without checking what was actually done. It's wrong both socially (it's unprofessional and even rude to expect the other person to do your work) and practically (entropy exists; leaving the entire pipeline up to a prediction model will eventually lead to the whole project breaking down).

This is the part of the article where I will happily call out people who may find themselves in the words below.

> A slop grenade is unreviewed, low-quality AI-generated content—like a bloated email, chat wall of text, document, or pull request—lobbed at someone else without checking or editing it first (<a href="https://noslopgrenade.com/" target="_blank" rel="noopener">source</a>).

Real productivity does not come from <a href="/blog/ai-makes-you-faster-but-not-productive" target="_blank" rel="noopener">chucking out as much output in as little time as possible</a>, so **stop handing over slop grenades to people**.

## Useful tips

#### Slash commands to keep in mind

If your harness of choice is Claude Code, open it up right now and type `/doctor`. This will run a detailed analysis on your local Claude Code setup and its usage. For example, it will warn you that you have an active MCP connector which you haven't used in a month, and yet it's wasting your context space for nothing.

Also, try to keep an eye on your context usage with `/context`. This will tell you exactly how many tokens were spent per-category. As a rule of thumb, you should try to keep the context usage at around 40% to 50%. Go above that and you may find the model starts hallucinating and forgetting its instructions.

#### About MCP connectors

You should absolutely be concerned about MCP connectors, and try disabling ones that aren't used.

The way most harnesses or chats (including both Claude Code and desktop/web chat) work is fetching all available tools from all connected MCPs whenever a new session is started. This means that every session starts with X amount of tokens already in context, before you even prompted anything.

Many connectors and plugins available to ChatGPT or Claude.ai come with a ton of available tools, and leaving all of them enabled and connected will be both expensive and limit the context window you have for a given task.

If you are on the developing side and offer your users an MCP connector, try and offer them a routed exposure setting. Instead of dumping all the tools in the response, return only one master "router" tool that sits in front of available tools. This way the connector stays enabled, but it only ever adds a single tool description into the context until the point that the user uses the MCP connector.

## What's next

Whether you like AI or not and whether you're comfortable with the current state of the economy and IT/tech sector, I'd say the cat's out of the bag here, and AI is here to stay in some shape or form (just like the internet did after the dot-com bubble burst).

If I had to guess, based on the fact that most of the topics I mentioned in this article are concerned with individual usage, I'd say 2027 will probably be either about more collaboration (for example, sharing those artifacts I mentioned) or more automation (better and more complex solutions around keeping and loading context).

If you want to discuss the topic feel free to reach out (or leave a comment on the [LinkedIn post](https://lnkd.in/p/dkBjxJKE)).