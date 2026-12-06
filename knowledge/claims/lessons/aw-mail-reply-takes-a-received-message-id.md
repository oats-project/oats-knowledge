---
type: Lesson
title: aw mail reply takes the id of a message you received; to continue a thread you started, send with --conversation-id alone
description: `aw mail reply <id>` refuses an id of a message you sent, and `aw mail send --conversation-id` refuses `--to` and `--subject`; a script that deletes its draft after a failed send in an && chain loses the body.
about: [system/aweb, system/oats-aweb]
kind: lesson
tags: [aw, mail, reply, conversation, thread]
timestamp: 2026-12-06
---

# What was found

A build lead continuing threads with its parent hit three refusals in one afternoon:
- `aw mail reply <message-id>` with the id of its own sent mail: "is one you sent; aw mail reply
  answers mail you received. To continue its conversation, run `aw mail send --conversation-id <id>
  --body-file <file>`".
- `aw mail send --conversation-id <id> --to <alias>`: "--conversation-id cannot be combined with
  recipient flags".
- `aw mail send --conversation-id <id> --subject <s>`: "A conversation's title is fixed".

# The lesson

To answer, reply to the newest message you RECEIVED in the thread. To add to a thread where the last
message is yours, run `aw mail send --conversation-id <id> --body-file <file>` with no recipient and
no subject. And never put `rm <draft>` after the send in an `&&` chain that ends in a command which
succeeds anyway (`| tail -1`): the draft goes even when the send failed.
