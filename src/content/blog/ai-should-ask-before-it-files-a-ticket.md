---
title: "AI Shouldn't File Your Tickets. It Should Ask First."
date: 2026-12-18
tags: [Prosody, human in the loop, Jira, ClickUp, verification]
excerpt: "The obvious AI fix for meeting follow-up is a bot that listens and pushes action items straight into Jira. I think that's the wrong default. Here's why Prosody drafts every ticket in full and then waits for a person to say yes."
---

Every team that plans work in meetings knows this moment. The call ends, everyone agrees on who's doing what, and a day later the tracker tells a different story. Sometimes the ticket was never written. Sometimes it was written with the wrong owner. Sometimes it's there, but the one detail that mattered (the deadline, the edge case, the reason) didn't make it out of the room.

None of this is anyone being lazy. Turning a conversation into tickets is slow, boring work that happens right after the meeting, exactly when everyone has moved on to the next one.

## The obvious fix, and why I didn't build it

The obvious AI answer writes itself: put a bot in the call, let it listen, have it pull out the action items, and push them straight into Jira. No human in the way. Fast.

I think that's the wrong default, and it's the same failure I wrote about in [Meat Proxy](/blog/meat-proxy). Generation got cheap. Verification didn't. A model can produce ten tickets in seconds. Nothing about that changes how long it takes someone to find out that ticket number four went to the wrong Daniel, or that "we should probably look at caching" was never a decision at all.

An unchecked ticket isn't free. It's workslop with an assignee. It lands in someone's sprint, they have to work out whether it's real, and the cost moves from the person who ran the meeting to the person who got the ticket. Do that a few times and the team stops trusting anything the tool creates, which puts you back where you started, plus a noisy backlog.

So when I built [Prosody](/work/prosody), three decisions came first. Everything else was built around them.

## 1. Nothing is created until a person says yes

Prosody drafts every follow-up from a meeting as a complete Jira issue or ClickUp task: assignee, priority, due date, sprint, epic, story points. Then it stops. A person on the team reviews each draft, changes whatever is wrong, confirms who it's really for, and only then does the ticket exist.

The point isn't that the AI is bad. The point is where the human sits. A review step that makes you write the ticket yourself is just the old manual work with extra steps. A review step that hands you a finished draft, shows what the meeting actually said, and flags when the owner is only a best guess turns checking into the cheap part. Reading a correct ticket and clicking confirm takes very little effort. Untangling a wrong one two weeks later does not.

That's the trade I care about: keep the speed of generation, and make verification cheap enough that people actually do it.

## 2. No bot joins the call

Prosody never joins your meetings. It works from the transcript Zoom, Microsoft Teams or Google Meet already made.

Partly that's practical. The transcript already exists, so a second recorder in the call adds nothing. But mostly it's about the meeting itself. People talk differently when an extra participant is listening, and plenty of companies don't allow third-party bots in their calls at all. A tool that only reads the file your meeting app already gave you doesn't ask anyone to change how they meet.

## 3. Only the real transcript counts

This one I learned the hard way. A user uploaded a meeting document that looked like a transcript: speaker names, lines of dialogue, a tidy list of actions at the end. It wasn't the export from the meeting tool. It was a write-up someone had prepared afterwards. The result was wrong in exactly the ways that matter: wrong speakers, wrong owners.

The tempting fix was to make the tool cleverer about every layout people might paste in. I went the other way. Prosody now accepts only the transcript exactly as Zoom, Teams or Google Meet produce it, and refuses anything edited or written up by hand, with a plain message saying why.

It sounds strict, and it is. But a ticket should trace back to something someone actually said in the meeting. Once the input is a summary of the meeting instead of the meeting, that link is broken, and no amount of careful drafting downstream brings it back.

## Closing the loop

Creating the ticket isn't the end of the story the meeting started. The question a team lead actually has a week later is simpler: *did the meeting turn into work?* So every ticket Prosody creates keeps its live status from Jira or ClickUp next to the meeting it came from. You can open last Tuesday's planning call and see what got done, what's stuck and what's overdue, without opening the tracker and searching.

## The general rule

Strip away the meetings and the trackers and this is the same lesson as every other system I've built where software acts on someone's behalf: **an action an AI proposes is a draft, not a fact, until something checks it.** In [PujaGuru](/work/pujaguru) the something was proof that a booking really happened. In Prosody the something is a person on the team, and the job of the software is to make that person's check fast enough that skipping it is never worth it.

If you want to see what that looks like in practice, there's a [full example meeting on prosody.co.in](https://prosody.co.in/sample): the transcript, the drafted tickets, the confirm step and the live status, with no sign-up.
