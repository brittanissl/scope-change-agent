# Scope Change Agent

**Can we just add one more thing?**

Every project manager has heard it. This agent reads your statement of work, your client's requests, and your meeting transcripts. It tells you which ones are in scope, and drafts the change order and the reply for the ones that aren't.

## Why I built it

Scope creep rarely shows up as one big ask. It shows up as five small, friendly ones in the same week, and some are said out loud in a meeting where nobody writes them down. My approach in consulting was to define the scope, define the end date, and turn new work into a paid change order. This agent puts that habit into rules anyone can use.

## What it does

1. Reads the statement of work and finds what was promised, excluded, and assumed
2. Goes through meeting transcripts for possible change requests, new deadlines, and promises your own team made
3. Sorts each request into one of five decisions and cites the section that supports it
4. Prices the change from your rate card and your team's hours
5. Drafts the change order and a friendly client reply
6. Updates a change log and a watch list so nothing gets lost

| Decision | What it means |
|---|---|
| In scope | You already promised it. Do the work. |
| Change order | It's new. Price it and get a signature first. |
| Trade | They want to swap one thing for another of similar size. |
| Assumption missed | The client's side slipped, and the plan has to move. |
| Needs answers | The request is too vague to judge. Here is what to ask. |

## What it catches in meetings

| Someone says | The agent hears |
|---|---|
| "We need somebody here the first day" | A new request |
| "Sure, no problem, we can do that" | A promise your team just made |
| "Go ahead, I'm fine with it" | A verbal approval that still needs a signature |
| "We moved the sale up to May 10" | A date that may conflict with pending changes |
| "You know what would be fun someday?" | A wish to ask about later |

Each one goes on a watch list with the speaker, the time, and the quote. Nothing becomes a change request until you confirm it.

## What it won't do

- It won't make up hours. If your team hasn't estimated the work, it says so and leaves the price blank.
- It won't send anything. Every reply is a draft for you to read first.
- It won't treat "she said it's fine" as approval. It checks who can approve and how.
- It won't quietly give work away. If you want to do a small request for free, it records what that favor was worth.

## See it in action

The sample is a made-up project with seven requests in one week. Two were already covered or could be traded, three were new work, one was a late file, and one was too vague to judge. **The three new requests came to $22,185 on an $84,000 project.**

The next status call added a surprise. The client approved the Canadian store out loud, but it would push go live past the sale date she had mentioned a few minutes earlier. The agent caught it.

**Start here**

- [The meeting transcript](samples/meeting-transcript.md) and [what the agent found](examples/meeting-review.md)
- [The week of requests](samples/requests.md) and [the agent's review](examples/scope-review.md)

**Then see the paperwork**

- [A finished change order](examples/change-order-001.md)
- [The client replies](examples/client-replies.md)
- [The change log](examples/change-log.csv) and [the watch list](examples/watch-list.csv)

## Try it

1. Click the green **Code** button on this page, choose **Download ZIP**, and unzip it
2. Start a new chat in Claude
3. Attach `SKILL.md`, everything in `rules` and `templates`, and everything in `samples`
4. Send this message

> Follow SKILL.md. Review these requests and this meeting transcript against the statement of work.

To use it on your own project, replace the sample files with your statement of work, your requests, your team's estimates, and a transcript exported from your meeting tool. Typed notes work too. The files are plain text, so another AI assistant may be able to run them too, but they were written for Claude.

If your Claude plan supports custom skills, you can also add this folder as a skill.

Before you upload a real contract or recording, check that your company and your client allow it, and that everyone knew the meeting was being recorded.

## What's in here

| File | Purpose |
|---|---|
| `SKILL.md` | The agent's instructions |
| `rules/decision-rules.md` | How it decides, including the gray areas |
| `rules/meeting-rules.md` | What it listens for in meetings |
| `templates/` | Blank change order, change log, and watch list |
| `samples/` | Made-up statement of work, requests, estimates, and meeting transcript |
| `examples/` | What the finished output looks like |

## Make it yours

Start with `rules/decision-rules.md`. That's where you set your own approach to small favors, vague requests, and late client files.

## Good to know

All companies, people, and numbers here are fictional. The agent supports your judgment and doesn't replace it. It isn't legal advice, so have the right person review anything that changes a contract.

Built by [Britta Nissl](https://www.linkedin.com/in/britta-nissl/) with Claude.
