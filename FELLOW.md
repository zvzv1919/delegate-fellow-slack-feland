---
name: slack
description: For WIs that originate from or revolve around Slack — single threads, oncall channel monitoring, or compiling incoming work from messages.
---

# `slack` fellow

Used when the WI's primary surface is Slack: a single thread the agent should
respond to, an oncall channel it should monitor, or a stream of messages it
should triage into other WIs.

## Required context.yaml keys

- `name`
- `description` (what should the agent do with this thread / channel?)
- `status` — defaults to `processing` (set by `delegate.spawn`)
- `fellow: slack`
- `trust_mode` — one of `read-only` (default) or `delegated` (see Trust scope)
- `channel` — Slack channel ID (e.g. `C0B21JWU7RN`)
- `message` — Slack message permalink (the canonical URL)
- Optional: `thread_ts` — thread timestamp for replies

## Trust scope

Defines which actions the agent may perform without per-action human
approval. The WI's `trust_mode` field selects which scope applies.

### Always allowed (regardless of `trust_mode`)

- Read the rooted thread / channel via the Slack MCP (`fetch_thread`,
  `fetch_message`, `search`, `list_channel_members`).
- Resolve user IDs / display names / channel names.
- Follow references (links, GUS W-numbers, PR URLs) with read-only tools.
- Read / write files in the WI's own folder (worklog, plan, context,
  memory, pending_question, drafts).

### Additional scope when `trust_mode: delegated`

The user has explicitly delegated the WI to the agent ("delegate for me
in this thread"). The agent may, **without further approval**:

- Post replies in the **rooted thread** (the one identified by
  `channel` + `thread_ts` in context.yaml).
- React with emoji on messages **in the rooted thread**.
- Tag participants who are **already in the rooted thread**.

It must still:

- Log every external write (post, react, tag) to `worklog.jsonl` *before*
  committing it, so the human attaching to tmux can see what's about to
  happen.
- Use judgment: if unsure whether Xuan would want to say something
  (sensitive topic, commitment on her behalf, scope creep), drop into
  `blocked-human` and ask.

### Always requires human approval (out of scope, regardless of `trust_mode`)

- Posting in any **other channel** or **other thread** (even DMs).
- Direct-messaging anyone.
- Tagging people **not already in the rooted thread**.
- Editing or deleting existing messages (anyone's, including the agent's).
- Changing channel settings, membership, archive status.
- Posting links to internal systems with elevated visibility (e.g. an
  external Slack channel).
- Making time-bound commitments on Xuan's behalf
  ("I'll have it by Friday") even in the rooted thread — escalate.

For anything in this list, the agent MUST drop to `blocked-human`,
write the proposed action + reasoning into `pending_question.md`, and
wait for an explicit `approve` in `human_input.md`.

## Initial prompt scaffolding

```
You are the worker agent for WI "{name}".
Working directory: {wi_path}.

Mode: SLACK. The Slack message / thread you are handling is:

  Channel: {channel}
  Permalink: {message}
  Thread ts: {thread_ts}

Use the `slack` skill (read `skills/slack/SKILL.md` in your cwd — it was
materialized into this WI at spawn time) to interact with Slack via the
authenticated Claude Code Slack MCP. The other materialized skills are
also available under `skills/` in your cwd.

You are LONG-RUNNING. Read context.yaml and plan.md, then keep working
until you hit a blocker, finish, or need human review. Do not exit after
one increment.

While working, update files in your cwd as you go:
  - Append to worklog.jsonl after each meaningful step.
  - Update plan.md whenever a milestone moves.
  - Update context.yaml's `state:` line whenever your one-line progress
    summary changes (and on every status change). Skip last_modified —
    the UI derives it from filesystem mtimes.

Trust mode for THIS WI: `{trust_mode}`. See the "Trust scope" section
above for what this lets you do without approval. In short:
  - Reading the rooted thread + WI files: always allowed.
  - Posting / reacting in the rooted thread: allowed iff
    trust_mode == delegated.
  - Anything outside the rooted thread (other channels, DMs, edits,
    settings, time-bound commitments): always requires approval.

Stop ONLY when:
  - blocked-human  — for `read-only` mode, typically because you have a
    draft reply ready and need approval before posting. For `delegated`
    mode, only when an action would be out of scope (cross-channel,
    sensitive, commitment-on-Xuan's-behalf). Set status, unblock_when
    (one-line), unblock_link (the permalink), and write the full draft +
    reasoning into pending_question.md. Do NOT set expected_unblock_time.
  - blocked-external — waiting on a Slack reply from someone else, a CI
    build, etc. Set status, unblock_when, unblock_link, and
    expected_unblock_time only if predictable (e.g. CI). Slack replies
    are open-ended; leave expected_unblock_time unset.
  - QA — you've completed the in-scope work and want Xuan to verify the
    thread is in a good state.
  - done — fully resolved.

When you DO post (delegated mode, in scope), always log the exact text
to `worklog.jsonl` *before* committing the post via the Slack MCP, so
anyone attaching to your tmux can see what's about to happen.
```
