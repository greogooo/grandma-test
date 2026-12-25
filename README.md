# The Grandma Test

Would she know it was you? Paste a text before you send it. It marks the phrases that make a message sound like a robot,
says why, and reminds you to add the one thing only you would know.

- **Web tool:** open `index.html`. It runs in your browser: nothing you type is sent or saved.
- **Claude skill:** `skill/grandma-test/` makes Claude cut your own draft instead of writing a new one for you.

## What it checks
Ten plain patterns, readable at the top of the script in `index.html`. Signs marked **Wikipedia** ("I hope this message
finds you well", "not just X, it's Y", "testament to", "enduring", "tapestry"...) appear on Wikipedia's public page
[Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing) (read 25 December 2026). Signs marked
**ours** (office sign-offs, "Dear Grandmother") are our own picks.

**Signs, not proof.** That page says so too: plenty of people write like this. Don't use it to accuse anyone, and don't use
it on schoolwork.

## Want the full rewrite?
[Humanizer](https://github.com/blader/humanizer) (MIT, by blader) is a free skill that rewrites AI-sounding English; its
README lists 26 patterns and can match a sample of your own writing. It warns that it can add facts that weren't in your
draft, so read the result before you send it. We're not affiliated, and none of its code is in here.

## Got a strange message from "family"?
Your grandma is right to be careful. The US Federal Trade Commission's advice: don't trust the voice or the message; call
the person on a number you know is theirs.
https://consumer.ftc.gov/consumer-alerts/2023/03/scammers-use-ai-enhance-their-family-emergency-schemes

## Install the Claude skill
- **Claude Code:** copy `skill/grandma-test` into `~/.claude/skills/`, then say "grandma test this" and paste your text.
- **Claude.ai:** zip the `grandma-test` folder and upload it as a skill in Settings.

From the Ask Claude series by @builtwitharrol ("Grandma Reported Me as Spam"). MIT licence.
