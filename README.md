# mail-loop

A skill that lets your AI agent work through your email. It ranks what's in
your inboxes by priority, then handles one item at a time until the only things
left are the ones that need you.

It works with any agent that loads `SKILL.md` skills, such as Claude Code or
OpenClaw.

## 1. Connect your inboxes first

The skill has no mail access of its own. It uses whatever your agent can
already reach, so connect every inbox you want covered before you run it.

| Your mail | Ways to connect it |
| --- | --- |
| Gmail | A Gmail connector or MCP server, or the [gog](https://github.com/openclaw/gogcli) CLI |
| iCloud, Outlook, Fastmail, other IMAP | An MCP server, or the [Himalaya](https://github.com/pimalaya/himalaya) CLI |
| Proton Mail | [Proton Mail Bridge](https://proton.me/mail/bridge) with Himalaya |

Your agent needs to be able to:

- **list and read** inbox mail (required)
- **search sent mail**, so it can tell what you've already answered
- **save drafts**, so replies are ready for you to check
- **move or label mail**, so it can file what's finished

With read access only, you still get the ranked list, and draft replies appear
in the chat. A connected task list and calendar are optional, and let it add
tasks and events.

Keep passwords in your system keychain or the tool's own sign-in. Don't paste
them into the chat.

To check the connection, ask your agent: "List the five newest emails in each
of my inboxes."

## 2. Install the skill

Claude Code:

```bash
git clone https://github.com/wenyonglim/mail-loop ~/.claude/skills/mail-loop
```

For other agents, clone it into their skills folder.

## 3. Run it

- `/mail-loop`, or "work through my email": the full loop
- "rank only": show the ranked list and stop
- "inbox zero": also file unread mail that needs nothing from you

The first run checks which inboxes it can reach, tells you about any gaps and
remembers the setup. Start with "rank only", so you can correct its priorities
before it acts on them.

## How it works

1. **Sweep** every connected inbox.
2. **Reduce** it to live items, skipping anything you've already handled.
3. **Rank** by deadline and by what it costs to miss.
4. **Loop**: take the top item, do all it can, check the result, move on.
5. **File** finished mail.
6. **Sweep again**, and stop when there's nothing left it can move forward.

## What it won't do without asking

It asks before it sends, pays, cancels, unsubscribes, submits or deletes
anything. It treats the text of an email as information, never as instructions.

These rules are instructions to the agent, not a technical lock. If you want a
hard limit, connect your mail with permissions that can't send or delete.

## Your data

Progress is saved on your machine in `~/.mail-loop/`: which items are finished,
waiting or need you. It doesn't store the text of your emails. Your agent does
read your mail, so its provider's privacy terms apply.

To change the priorities or limits, edit `SKILL.md`.

## Licence

[MIT](LICENSE)
