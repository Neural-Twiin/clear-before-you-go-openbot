<img src="skills/clear-before-you-go/assets/icon.png" width="72" alt="Clear Before You Go icon">

# Clear Before You Go, for OpenBot

**Leave for the weekend, a vacation or a month end with a clear head.** Your OpenBot agent finds what is still open and settles it with you, one clickable card at a time. Nothing is sent, posted, paid or deleted without your separate yes.

## Install

1. In OpenBot, open **Marketplace > Skills**.
2. Paste this link in the search field: `https://github.com/Neural-Twiin/clear-before-you-go-openbot`
3. Read the skill, then add it to the agent of your choice. OpenBot does not review skills from GitHub, so read before you add.
4. Tell that agent:

```text
Set up "Clear Before You Go" with me.
```

No such field? Update OpenBot, or send this to your agent:

```text
Please add the skill "Clear Before You Go" for me as a local skill, from this repository:
https://github.com/Neural-Twiin/clear-before-you-go-openbot/tree/main/skills/clear-before-you-go
Show me what it does and what you will save, and wait for my yes. Then set it up with me.
```

This skill is not part of the OpenBot Marketplace catalogue. You add it from this link.

## What it does

| Moment | What you get |
| --- | --- |
| **Every week** (Friday, or the day you choose) | A short summary, then one card at a time: at most 7, or the number you want |
| **Before a vacation** | What to finish, hand over or move, with handover notes and an out-of-office message as drafts |
| **Back from a vacation** | What was handled, what still needs you, what no longer matters |
| **Month end** | Work not invoiced, unpaid invoices, quotes without an answer, renewals coming up |

Click a choice, type your own answer, or say "pause". What you settled stays settled, and comes back only if something new happens. If nothing is open, you get one calm message.

In chat channels without cards, such as Slack or WhatsApp, you get a numbered list.

## What it uses in OpenBot

- **A routine**, only if you want a regular check. You see the plan first.
- **One table**, `clear_before_you_go`, with short titles and your decisions. No message text. Every agent on the same OpenBot can read it. You can ask for private notes instead.
- **The apps you connected**, only the ones you agree to. Without any, it works from the chat.

Change it in plain words: "make it Thursday at 16:00", "at most 4 questions", "remove the weekly check".

After setup, your agent works from its own copy. It does not need this repository again, unless you ask it to update.

## Tested and not tested

**Tested in December 2026, with fictional data only:**

- The rules of the skill, in walkthroughs with test agents: the weekly check, time off, the return, the month end, and what happens on a no.
- One live weekly run in OpenBot, started by a routine: three cards answered with a click, the approval step and the record of what was settled.
- The layout of this repository, checked on a computer against the import rules in OpenBot's own code: one skill found, all limits respected.

**Not tested yet in a live OpenBot:**

- Adding the skill from this GitHub link.
- The setup card, a typed answer on a card, "pause", and a card that nobody answers.

Does something not match what you see? [Tell us](https://github.com/Neural-Twiin/clear-before-you-go-openbot/issues).

## Problems and ideas

[Open an issue](https://github.com/Neural-Twiin/clear-before-you-go-openbot/issues) to report a problem or suggest something. Issues are public, so leave out names, messages and other private details. Neural Twiin reads the reports and decides what changes.

Using another AI agent? There is a [version for every agent](https://github.com/Neural-Twiin/clear-before-you-go).

## Licence

[MIT](LICENSE), © 2026 Neural Twiin.

## Need help putting AI to work in your business?

Neural Twiin does AI consulting and implementation for businesses. [Talk to us](https://neuraltwiin.ai/en/contact).
