# The request ledger

One file where everything I ask my AI agents for gets a number. Long chats get summarised, and a request from Monday can drop out without anyone noticing. A line in a file stays.

There are four rules. Every request gets a number and an owner. It goes on the owner's own checklist before work starts. Done means delivered. And one agent chases whatever is stuck.

## 1. Make the file

Save this as `ledger.md`, in a folder all your agents can open. R1 is an example, so delete it.

```markdown
# Requests

| No. | Asked | In my words | Owner | Tag | Status | Result |
|---|---|---|---|---|---|---|
| R1 | 5 Jan | make sign-up faster | builder | builder-1 | open | |
```

The tag is the name of that request's line on its owner's own checklist. It's how the two files stay matched when two requests sound alike.

## 2. Pick one agent to keep it

It gives out every number, and nobody else writes in the file. If two agents did, both could read the same last number and you'd have two R12s.

Paste this into its instructions. In Claude Code that's the file `CLAUDE.md`. In Codex it's `AGENTS.md`. Agents that work in the same folder share that file, so there, paste it as the first message of the chat instead.

```text
You keep ledger.md. Only you write
in it.

1. When I ask for something, add a
   row: the next number, my own
   words, an owner, and the status
   "open". Leave the tag empty.
2. When I say "check the ledger",
   read every checklist-*.md beside
   it. Every line there has a tag,
   like builder-1. Find its row by
   the tag, never by the wording.
   - A row has the tag: use it.
   - No row has it, but the line
     gives a number, like R2: put
     the tag in row R2.
   - Neither: add a row, with the
     next number, the tag and that
     agent as owner.
   Then copy the line's status and
   result into its row.
3. Tell me every row that isn't done
   and didn't change in this check:
   who owns it, and what it's
   waiting for.
4. Mark a row "done" only when its
   result is there to open.

Never copy a password or a key into
the ledger. Write where it's kept.
```

## 3. Paste this into every other agent's instructions

Swap NAME for the agent's name.

```text
ledger.md holds everything I ask
for. Read it, but never write in it.
Your checklist is checklist-NAME.md,
in the same folder.

1. At the start of every chat, read
   the ledger. First, where a line
   on your checklist says "no
   number", copy in the number from
   the row with its tag, even if the
   line is blocked or done. Then
   take on any open row that names
   you as owner and isn't on your
   checklist yet.
2. Before you start on a request,
   give it one line on your
   checklist: a tag (NAME-1, NAME-2
   and so on, never used twice), its
   number from the ledger or "no
   number", and what I asked for,
   written so it makes sense without
   the chat.
3. Give it one status: open, blocked
   or done. Done means delivered:
   sent to me to review, merged or
   live. Add the link or the file.
   Started doesn't count.
4. If you're blocked, write down
   what you're waiting for, and
   carry on with something else.

Never write a password or a key in
your checklist.
```

## 4. Wake the keeper

It only checks when something wakes it. Type "check the ledger" each morning. In Claude Code, `/loop 3h check the ledger` asks it every three hours while that chat stays open, for up to 30 days.

With only one agent, it has both jobs. Paste both sets of rules, without "Read it, but never write in it", and say "check the ledger" at the start of every chat.
