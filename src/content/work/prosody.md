---
title: Prosody
stack: [Django, Next.js, Celery, Redis, MySQL, RoBERTa, Jira, ClickUp]
year: 2026
status: "VERIFIED — LIVE"
url: "https://prosody.co.in"
summary: "Turns Zoom, Microsoft Teams and Google Meet transcripts into complete Jira and ClickUp tickets that a person confirms before they're created. No bot joins the call."
featured: true
order: 0
---
# Meetings decide the work. The tickets should say the same thing.

Engineering and product meetings are where work gets decided, and the tracker is where it gets done. In between, things get lost: a ticket that's never written, one written for the wrong person, or one missing the detail that mattered. Tools that push raw AI action items straight into Jira make it worse, filling backlogs with tickets nobody checked.

**[Prosody](https://prosody.co.in)** closes that gap. Upload the transcript your meeting tool already made, and Prosody drafts every follow-up as a complete ticket. A person on the team reviews each one, confirms who it's really for, and only then is it created.

## What it does

1. **Upload the transcript**: a `.vtt` file from Zoom or Microsoft Teams, or the Google Meet transcript downloaded from Google Docs. No bot joins the call and nothing records it.
2. **Review the drafts**: each follow-up arrives as a full ticket for [Jira](https://prosody.co.in/for-jira) or [ClickUp](https://prosody.co.in/for-clickup), with assignee, priority, due date, sprint, epic and story points, and the assignee matched to a real account in that tracker.
3. **Confirm**: nothing reaches the tracker until a person says yes. Every confirmation, edit or rejection is recorded, so the team can see how often the drafts were right.
4. **Follow through**: each ticket's live status from the tracker shows next to the meeting it came from, so "did this meeting turn into work?" has an answer.

There's a [full example meeting](https://prosody.co.in/sample) on the site that walks through all four steps without signing up.

## A tone timeline for every meeting

Alongside the tickets, Prosody scores each line of the meeting for **valence, arousal and dominance**, using a RoBERTa regressor fine-tuned on the EmoBank dataset. Training used a Concordance Correlation Coefficient loss rather than plain MSE, because MSE lets a model collapse towards the dataset mean and still look accurate, and the label set's own noise ceiling is reported next to the model's scores instead of being glossed over. What the scores do and don't mean is written up on [the emotion model page](https://prosody.co.in/emotion-model).

## The engineering that made it hold up

**Multi-tenant from day one.** Every query is scoped to its company, and one Jira site or ClickUp workspace can belong to only one Prosody workspace, a rule that came from real use rather than a spec. When a team's Jira site is replaced, the old one is kept as read-only history instead of being mixed into the new one.

**Ticket creation that never doubles up.** Tickets are created asynchronously with Celery and Redis. Creation is idempotent, so a retry after a timeout finds the ticket that already exists instead of filing it twice. Every outbound call to Jira or ClickUp goes through a per-company circuit breaker with timeouts, and tracker tokens are encrypted at rest.

**Real Jira configurations, not just the sandbox.** Customer projects have their own issue types, required custom fields, Scrum and Kanban boards, and team-managed quirks. Prosody reads each project's real setup so a confirmed ticket goes through on the first try, and asks only for what the meeting didn't say.

**Live status, pushed rather than polled.** Ticket changes arrive through Jira and ClickUp webhooks, with a scheduled reconciliation as a safety net because neither platform guarantees delivery, and are pushed to open browser tabs in real time. The first real Jira delivery showed that its OAuth webhooks authenticate differently from what the general documentation describes, which only a live test could catch.

**Strict about its input.** Prosody accepts only the standard transcript exports from Zoom, Teams and Google Meet, and refuses edited or hand-written files with a plain message, so every ticket traces back to something someone actually said.

**Hardened in public.** Rate limits on every endpoint, login lockout, private transcript storage, a [security page](https://prosody.co.in/security) that states exactly what Prosody can and can't do in each tracker, and a third-party audit whose findings were fixed one commit at a time.

Prosody runs in production on an Oracle Cloud ARM VM, alongside an unrelated app, with its own database, Redis logical DB, systemd services, nginx site and TLS certificates, so neither deployment can affect the other.
