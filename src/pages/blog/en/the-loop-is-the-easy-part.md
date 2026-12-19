---
layout: ../../../layouts/_partials/RetroBlogPostLayout.astro
title: The loop is the easy part
author: Michael Di Prisco
description: An agent is just a loop. A well-made agent is not, and I built one to see how far apart they are.
date: 2026-12-20
AISupport: mid
lang: en
hasTranslation: true
customTranslationUrl: /blog/il-loop-e-la-parte-facile
---

*Before anything else: mikrobo, the small harness this post is about, is now open source. The link is at the end, right after the part where I explain why you should not use it.*

In December, during one of our training sessions at Jointly, somebody asked a question none of us could answer properly: what is actually under Claude Code? We use it every day and we all have opinions on its moods, but nobody in the room had ever looked under the hood, mostly because there is no hood to lift. So we did the next best thing and built a very small car.

It took half an hour and a few colleagues. Ollama's JavaScript SDK, a model with about two billion effective parameters running on a laptop, a loop that sent the conversation to the model and ran whatever tool it asked for, and exactly one tool, which returned a date. We asked the model something about a date, the model asked our tool, our tool answered, and the model told us. A complete agent, in the time it takes to have lunch.

That is the moment everybody who builds one of these reaches sooner or later, the moment you say "oh, so an agent is just a loop". It is true, and I have the commit to prove it. It is also the least useful true thing I learned this month, because an agent is a loop in the same way a car is an engine with a chair bolted on top. A well-made agent is not a loop at all, and the rest of this post is about the distance between the two.

## The day before yesterday

Writing even that much by hand showed me how much I was taking for granted. The model does not know what day it is, and the tool description has to say so explicitly, otherwise it guesses. "Today" depends on a time zone, so the tool has to pick one. Then came the question that stopped me: what day was the day before yesterday? It is today minus two days, a very stupid thing to compute, and still I struggled to decide how to structure it. Should the tool understand the sentence, or should the model? I asked Claude to help me think it through, and the answer is the shape the tool still has: the model turns the words into a number, the tool only adds that number of days to today. One integer parameter, `days_offset`, and a description with examples (-1 for yesterday, -7 for a week ago) to teach the model how to fill it.

The loop, the part everybody calls easy, already had its own details after half an hour. A limit of twelve consecutive steps (later raised to 25), because small models sometimes get stuck calling tools in circles. Errors returned to the model as the tool's result instead of stopping the program, so the model can read them and correct itself. A low temperature, because tool calls get much more precise with it. None of it is hard, but you have to know it, and that was one tool returning a date.

## Very far

At that point I understood what was under the hood, and the more interesting question was a different one: how far is an agent from a loop? The answer is very far, and I found out by trying to close the distance.

I could not do it alone. I have two small kids, my free time comes in slices of forty minutes after they fall asleep, assuming they fall asleep, and nobody writes a harness in slices of forty minutes. So after exploring the first tools by hand I moved to the way I work every day: coordinating Claude Code instead of typing. From there it wrote most of the code and I kept the decisions. Every larger feature started as a plan, a file with my request copied verbatim, the questions Claude asked before starting, my answers, the steps, and at the end what was really built and the decisions taken along the way.

The questions were where I learned the most. When I asked for a `/schedule` command that accepted intervals like `5m` and `2m`, Claude asked me how it should tell five minutes from two months. I had not seen the collision. The answer, `mo` for months, is written in the plan. Other times it proposed a default, like keeping MCP servers off until I turn them on, and I accepted it after reading why. That is how working with an agent on a real codebase went for me: the decisions stayed mine, and it kept finding the ones I did not know I had to take.

## Everything around the loop

The first real difference between an agent and a loop shows up when you give it a shell. A loop with a date tool cannot do damage. A loop with `bash` can, and not only because the model makes mistakes: it reads files and web pages, and any of them can contain instructions that look like they come from me.

The sandbox was my input, and the one part where I studied before asking for help. I looked at what macOS makes available and settled on Seatbelt, the mechanism behind `sandbox-exec`. Apple marks the command as deprecated, but the mechanism underneath is alive, and OpenAI's Codex uses it too. Then I asked Claude Code to help me implement it, and every rule ended up with a reason behind it. Commands can write only in the workspace, the temp folder and the npm cache. They cannot read credential folders like `.ssh` or `.aws`, the keychain, browser data or `.env` files. They cannot reach the system services that open other apps or read the clipboard. The network is off unless I turn it on, and the command starts with a minimal environment, so no API key or token from my shell reaches it. Linux has its own tools for this, bubblewrap for one, but I did not do that part: there, execution is disabled instead of running unprotected.

The holes I did not see are a different story, and Claude Code found them. The first one was inside my own sandbox: the workspace was writable, `.git` included, and a hook left in `.git/hooks` would run later, outside the sandbox, the next time I use git. Now `.git/hooks` and `.git/config` are off limits, and I would not bet that those two paths close every way around it. The second was in the git tools. They only read, so I considered them safe. They are not: a repository can carry a `.git/config` whose settings name programs for git to run, like `core.fsmonitor`, which git launches every time it refreshes its index, so a read-only `git status` or `git diff` on a hostile repo can execute commands. The tools now call git without a shell, with options that turn off the mechanisms I know of, and a dedicated test uses a hostile config to prove it. Curiously, while I was writing this article I read online that this same trick, through `core.fsmonitor`, had worked against Claude Code itself and several other coding agents, in a class of vulnerabilities the researchers called [GitSpawn](https://labs.cloudsecurityalliance.org/research/csa-research-note-gitspawn-ai-coding-agent-rce-20260903-csa/). Claude Code fixed that path in version 2.1.196. The third hole was in the interface. The page listens only on `127.0.0.1`, and I thought that was enough. It is not, because of DNS rebinding: a site open in the browser can point its own domain to `127.0.0.1` and send requests to the page that approves commands. The page now checks the `Host` header and requires a random token, generated at every start, on every call.

That is the part of the experiment I think about most. The agent that was helping me build an agent saw the ways an agent gets attacked better than I did.

## The voice still counts

I ran everything I described on that same small model, on a laptop, and it works. It built a small JavaScript library with simple functions. I have not tested it on anything more complex, and I would not draw conclusions beyond that.

The real limit is the context. A small model has little room and loses track quickly, and that shaped the harness more than any feature. MCP servers start disabled, because one server can fill the prompt with tool descriptions the model does not need. Rules files are capped at 8,000 characters each and 20,000 overall. Command output is clipped at 20,000 characters. A good part of the code exists to keep information away from the model, not to give it more.

This is [Harness is King](https://cadienvan.github.io/blog/en/harness-is-king/) seen from the other side. There I wrote that the model sets the ceiling and the harness decides how much of it you reach. Building one, I saw that with a small model the harness has to carry much of the intelligence itself: precise descriptions, examples, limits and checks inside every tool. I am convinced that with a state of the art model I could give it much more complex tools with much less code written inside them. The model is not the whole show, but it is a big part of it.

## The minimum

I want to be precise about what I built. mikrobo guarantees the minimum and nothing more: as long as its commands stay in the sandbox, the agent will not, for whatever reason, start formatting my disk. I am sure the work is not finished, because every time I looked closely at a part of it, alone or with Claude Code, something new came out. I would not use it in production. It is an experiment, and I am telling it for what it taught me, not for the tool itself.

What it taught me is the size of the distance between the loop we wrote in half an hour and the tools I use every day. Claude Code and the tools like it look like a model connected to a terminal, and behind them there is a long, complicated engineering process made of questions like the ones I met in a few days: what happens if the repository is hostile, if a web page is hostile, if the model gets confused, if the user approves without reading. We take all of that for granted. I did too, until I tried to build a small piece of it myself.

## mikrobo is open source

mikrobo is now open source, under the MIT license: [github.com/cadienvan/mikrobo](https://github.com/cadienvan/mikrobo). It talks to Ollama and to any OpenAI- or Anthropic-compatible server, only through its web page, and it runs commands only on macOS, where the Seatbelt sandbox is available. It is a study project at version 0.1, and it will stay one.

If you open it, I suggest starting from `MIKROBO.md` rather than from the code. It holds the rules every agent follows when it works on the repository, from how to check that the tests can actually fail to what must never appear in a log, and it tells how this was built better than the code does.

And if it helped you see what sits under the tools you use every day, leave it a star.
